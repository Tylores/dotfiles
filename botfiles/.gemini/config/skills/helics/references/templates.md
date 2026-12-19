# HELICS Python Code Templates

## 1. Value Publication & Subscription Exchange
```python
import logging
import helics as h

logger = logging.getLogger(__name__)

# Defining state (MUST occur before helicsFederateEnterExecutingMode)
pub = h.helicsFederateRegisterGlobalTypePublication(
    vfed, "grid_voltage", h.HELICS_DATA_TYPE_DOUBLE, "V"
)
sub = h.helicsFederateRegisterSubscription(vfed, "grid_voltage", "V")
h.helicsInputSetDefaultDouble(sub, 120.0)

# Executing state
granted_time = h.helicsFederateRequestTime(vfed, requested_time)
if h.helicsInputIsUpdated(sub):
    voltage_reading = h.helicsInputGetDouble(sub)

h.helicsPublicationPublishDouble(pub, 120.1)
```

## 2. Message Endpoint Exchange
```python
import helics as h

# Defining state
ep_tx = h.helicsFederateRegisterGlobalEndpoint(vfed, "controller_tx", "")
ep_rx = h.helicsFederateRegisterGlobalEndpoint(vfed, "actuator_rx", "")

# Executing state
granted_time = h.helicsFederateRequestTime(vfed, requested_time)
h.helicsEndpointSendBytesTo(ep_tx, b"ACTIVATE_BREAKER", "actuator_rx")

while h.helicsEndpointHasMessage(ep_rx):
    msg = h.helicsEndpointGetMessage(ep_rx)
    payload = msg.data.decode()
    source = msg.source
    message_time = msg.time
```

## 3. Iterative Convergence Loop
```python
import helics as h

iteration_state = h.helics_iteration_result_iterating
iteration_count = 0
max_iterations = 50  # Prevents infinite algebraic-loop deadlock

while iteration_state == h.helics_iteration_result_iterating:
    if iteration_count >= max_iterations:
        raise RuntimeError(
            f"HELICS iteration failed to converge at t={requested_time} after {max_iterations} cycles."
        )

    granted_time, iteration_state = h.helicsFederateRequestTimeIterative(
        vfed, requested_time, h.helics_iteration_request_iterate
    )

    val = h.helicsInputGetDouble(sub)
    out = compute_physics(val)
    h.helicsPublicationPublishDouble(pub, out)
    iteration_count += 1

    if check_convergence(val, previous_val):
        granted_time, iteration_state = h.helicsFederateRequestTimeIterative(
            vfed, requested_time, h.helics_iteration_request_no_iteration
        )
```
