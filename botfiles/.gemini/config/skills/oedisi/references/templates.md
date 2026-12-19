# OEDISI Component Templates

## 1. Configuration Schemas (`schemas.py`)
```python
from pydantic import BaseModel, Field


class StaticInputs(BaseModel):
    name: str
    end_time: float
    step_size: float
    port: int | None = None


class InputMapping(BaseModel):
    grid_voltages: str = Field(description="Subscription topic for grid voltages")
```

## 2. FastAPI Wrapper (`server.py`)
```python
import json
import logging
from fastapi import BackgroundTasks, FastAPI, HTTPException
from pydantic import ValidationError
from oedisi.types.common import BrokerConfig, ServerReply
from .schemas import InputMapping, StaticInputs

logger = logging.getLogger(__name__)
app = FastAPI()


@app.post("/configure")
async def configure(config: dict[str, object]) -> ServerReply:
    try:
        static = StaticInputs.model_validate(config.get("static_inputs", {}))
        mapping = InputMapping.model_validate(config.get("input_mapping", {}))

        with open("input_mapping.json", "w", encoding="utf-8") as f:
            json.dump(mapping.model_dump(), f)
        with open("static_inputs.json", "w", encoding="utf-8") as f:
            json.dump(static.model_dump(), f)

        return ServerReply(status="configured")
    except (ValidationError, OSError, ValueError) as err:
        logger.error("Configuration validation failed: %s", err)
        raise HTTPException(status_code=400, detail=f"Invalid configuration: {err}") from err


@app.post("/run")
async def run(broker_config: BrokerConfig, background_tasks: BackgroundTasks) -> ServerReply:
    from .federate import run_simulator

    background_tasks.add_task(run_simulator, broker_config)
    return ServerReply(status="running")
```

## 3. HELICS Federate Loop (`federate.py`)
```python
import json
import logging
import helics as h
from oedisi.types.common import BrokerConfig
from oedisi.types.data_types import PowersReal, VoltagesMagnitude
from .schemas import StaticInputs

logger = logging.getLogger(__name__)


def run_simulator(broker_config: BrokerConfig) -> None:
    logger.info("Starting simulator background task thread...")
    vfed = None

    try:
        with open("static_inputs.json", encoding="utf-8") as f:
            static = StaticInputs.model_validate(json.load(f))

        with open("input_mapping.json", encoding="utf-8") as f:
            mappings: dict[str, str] = json.load(f)

        fed_info = h.helicsCreateFederateInfo()
        h.helicsFederateInfoSetCoreTypeFromString(fed_info, "zmq")
        h.helicsFederateInfoSetCoreInitString(
            fed_info,
            f"--broker_address=tcp://{broker_config.broker_ip}:{broker_config.broker_port} --federates=1",
        )
        vfed = h.helicsCreateValueFederate(static.name, fed_info)

        subs = {
            name: h.helicsFederateRegisterSubscription(vfed, pub, "")
            for name, pub in mappings.items()
        }
        for sub in subs.values():
            h.helicsInputSetOption(sub, h.HELICS_HANDLE_OPTION_CONNECTION_OPTIONAL, 1)

        pub = h.helicsFederateRegisterPublication(
            vfed, f"{static.name}/output", h.HELICS_DATA_TYPE_STRING, ""
        )

        h.helicsFederateEnterExecutingMode(vfed)
        logger.info("Entered HELICS executing mode.")

        current_time = 0.0
        while current_time < static.end_time:
            granted_time = h.helicsFederateRequestTime(vfed, current_time + static.step_size)
            if granted_time > static.end_time:
                logger.info("Granted time %s exceeds end time %s; exiting.", granted_time, static.end_time)
                break

            if h.helicsInputIsUpdated(subs["grid_voltages"]):
                raw = h.helicsInputGetString(subs["grid_voltages"])
                _voltages = VoltagesMagnitude.model_validate_json(raw)

            output = PowersReal(values=[5.0], ids=["node_1"])
            h.helicsPublicationPublishString(pub, output.model_dump_json())
            current_time = granted_time

    except Exception:
        # Top-level background-thread boundary: log full traceback before exiting
        logger.exception("Simulator background task failed with unhandled exception")
        raise

    finally:
        if vfed is not None:
            logger.info("Cleaning up HELICS federate...")
            h.helicsFederateDisconnect(vfed)
            h.helicsFederateFree(vfed)
        h.helicsCloseLibrary()
        logger.info("Simulator background task terminated.")
```
