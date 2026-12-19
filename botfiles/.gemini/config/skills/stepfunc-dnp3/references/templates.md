# Step Function I/O DNP3 Templates

## 1. Static Database Configuration
```rust
use dnp3::app::PointClass;
use dnp3::outstation::database::{
    AnalogConfig, BinaryConfig, CounterConfig, DatabaseConfig,
    EventAnalogVariation, StaticAnalogVariation,
};

fn configure_outstation_database() -> DatabaseConfig {
    DatabaseConfig {
        binary_inputs: vec![
            BinaryConfig::default(),
            BinaryConfig {
                clazz: PointClass::Class1,
                ..Default::default()
            },
        ],
        analog_inputs: vec![AnalogConfig {
            clazz: PointClass::Class2,
            deadband: 0.5,
            static_variation: StaticAnalogVariation::Group30Var5,
            event_variation: EventAnalogVariation::Group32Var7,
        }],
        counters: vec![CounterConfig {
            clazz: PointClass::Class3,
            ..Default::default()
        }],
        ..Default::default()
    }
}
```

## 2. Async Outstation Control Handler
```rust
use dnp3::app::{BinaryInput, CommandStatus, Flags, Group12Var1};
use dnp3::outstation::{ControlSupport, DatabaseHandle, OperateType, UpdateOptions};
use std::time::{Duration, SystemTime};

struct MyControlHandler {
    db_handle: DatabaseHandle,
}

impl ControlSupport<Group12Var1> for MyControlHandler {
    fn select(
        &mut self,
        _control: Group12Var1,
        index: u16,
        _db: &mut DatabaseHandle,
    ) -> CommandStatus {
        if index > MAX_VALVE_INDEX {
            return CommandStatus::NotSupported;
        }
        CommandStatus::Success
    }

    fn operate(
        &mut self,
        _control: Group12Var1,
        _index: u16,
        _op_type: OperateType,
        _db: &mut DatabaseHandle, // Never capture this borrowed reference
    ) -> CommandStatus {
        let mut db_clone = self.db_handle.clone();

        tokio::spawn(async move {
            tokio::time::sleep(Duration::from_secs(5)).await;
            db_clone.transaction(|db| {
                db.update(
                    VALVE_LIMIT_SWITCH_INDEX,
                    &BinaryInput::new(true, Flags::ONLINE, SystemTime::now().into()),
                    UpdateOptions::detect_event(),
                );
            });
        });

        CommandStatus::Success
    }
}
```

## 3. Master Closed-Loop Command Verification
```rust
use std::time::{Duration, Instant};

if current_telemetry_state(STATUS_INDEX) == TargetState {
    return Ok(());
}

let cmd_status = master.select_and_operate(control, cmd_index).await?;
if cmd_status != CommandStatus::Success {
    return Err(CommandError::Rejected(cmd_status));
}

let timeout = Duration::from_secs(15);
let start = Instant::now();
while start.elapsed() < timeout {
    if current_telemetry_state(STATUS_INDEX) == TargetState {
        return Ok(());
    }
    tokio::time::sleep(Duration::from_millis(100)).await;
}

Err(CommandError::ExecutionTimeout)
```
