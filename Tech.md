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