## Buildings
```mermaid
flowchart TB
  base[Main Base] --> generator[Power Plant] 
  base --> storage[Storage]
  base --> module[Module]

  storage --> radar[Radar Dome]
  module --> factory[Vehicle Factory]
  module --> harbor[Harbor]
  storage --> factory

  radar --> techcenter[Tech Center]
  radar --> starport[Starport]
  factory --> trader[Trade Platform]
  techcenter --> purifier[Ore Purifier]
```

## Defenses
```mermaid
flowchart TB
  module[Module] --> wall[Wall]
  module --> gate[Gate]
  module --> bunker[Bunker]
  factory[Factory] --> turret[Turret]
  radar[Radar Dome] --> aaturret[AA Turret]
  radar --> howitzer[Grand Howitzer]
  radar --> field[Force Field Generator]
  radar --> televator[Televator]
  techcenter[Tech Center] --> launchpad[Launch Command]
  techcenter --> uplink[Orbital Strike Uplink]
```