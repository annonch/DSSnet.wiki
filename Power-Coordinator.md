

## Usage ##
 use `-h` option to see at command prompt
- `-ip`    is not really used because we bind to any ip available
- `-port`  port reserved for power coordinator default 50021 
- `-IED`   ied file path : FULL PATH
- `-cf`    circuit file : FULL PATH
- `-et`  end time for simulator. when an event is processed with a time greater than the end time all monitors are 
exported.
- `-ts`  time step for simulator to solve on. determines time solved between synchronization events. default 0.001
- `-mode`  mode for simulator to use : snap, harmonics, duty, direct, dynamics
- `mode_number` should probably not be changed because it advances the clock. Typically the clock is advanced by the network coordinator.

## API ##

### get_vsource ###
- inputs:
- outputs: tuple of vsource voltage values



### energyStorage(name,p1,p2,p3) ###
- All energy storage devices are assumed 3 phase. 
- inputs: name of energy storage device, power for each phase respectively
- output 'ok'

### get_gen(gen_id,t) ###
- inputs: generator id (from IED file) and time in float
- output: str of value of generator at time t



## Error codes : 

- `-1` : can not start engine DLL - maybe try installing OpenDSS 'for this user only'
- `-2` : invalid solution mode use snap, harmonics, dynamic, direct, or duty
- `-3` : invalid mode_number given
- `-4` : can not find function handler
- `-5` : can not find function handler

