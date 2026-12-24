# Puran Water

**Deeper engineering, delivered faster.**

Puran Water's founder is a builder, owner and operator of industrial wastewater and waste-to-value plants first. Puran
Water began, and continues to be iterated, as the agentic tools that work called for.

Teams of specialist AI agents now engineer these plants across the asset's life: development, engineering, procurement
and operations. A licensed engineer makes every decision.

[Website](https://puranwater.com/) · [Ask us through your agent](https://puranwater.com/#mcp) · [Book a call](https://calendar.app.google/M1jzSdCB51sYiWux6) · [How PuranOS works](https://github.com/puran-water/PuranOS-public)

![A whole biogas plant modelled in 3D from its drawings and records](assets/plant-model.jpg)

*An operating biogas plant, modelled whole from its drawings and records. The same model carries the plant's
digital twin.*

## What the agent teams deliver

Most of this is in use on real projects and a live plant. The rest is built and tested, waiting for its first
project. [The capability notes](https://github.com/puran-water/PuranOS-public/blob/main/docs/current-state.md) give
the standing and limits of each.

### A plant design from your basis

Agents size every process unit, close the whole-plant mass and heat balance with its recycles, and draw the block
flow diagram and stream table for each scheme. The same basis carries into a technical proposal, a priced offer and
a front-end engineering package: datasheets, P&IDs, layouts, line and load lists. Computed values stay separate from
the values you supplied and from open questions.

![Coordinated P&ID sheets, a block flow diagram, a process datasheet, a stream table, a line list and a calculation sheet from real projects](assets/engineering-package.jpg)

*Sheets from real packages: a coordinated P&ID set, a block flow diagram, a process datasheet, a stream table, a line
list and a calculation sheet. Identifiers masked.*

![A hydraulic profile of a water reuse plant: tanks, water levels, pumps and the energy line through a membrane bioreactor and reverse osmosis](assets/hydraulic-profile.png)

*A hydraulic profile drawn from the plant's levels and pumped lines: water levels in blue, the energy line in red. A
review drawing; levels marked P are proposed.*

### The plant on its site, in 3D

Agents fit the plant to its site, lay out equipment and piping, and build a browser-viewable 3D model in which every
item is sized from the vendor submittal on record. Civil agents study stormwater from terrain data and design
drainage, grading and plant roads. Structural agents draft liquid-retaining concrete tank designs; those checks are
being requalified.

![A site plan, a 3D model of a water reuse plant and a cutaway of a containerised pilot plant](assets/layout-to-3d.jpg)

*From a site plan to 3D: a water reuse plant and a containerised pilot plant. Review models, not issued designs.*

![A 3D model of a gas compression bay with its compressor, coolers, filters, vessels and routed piping](assets/gas-bay-model.jpg)

*One bay of a biogas plant expansion, modelled before it is built: low-pressure gas in blue, high-pressure gas in
orange, each line routed from the P&ID. The existing plant and the membrane rack are left out. A review model, not an
issued design.*

### The control system, from one basis

Agents write a complete control philosophy package from one control basis: narrative, I/O list, cause-and-effect
matrix, alarm schedule, sequence charts and P&ID tag redlines. A house library of control recipes, each accepted on
a real project, covers about fifty process families. Control code is built and tested offline on two independent
toolchains and a soft PLC before anyone touches a live controller.

### A calibrated twin of the operating plant

A live twin reads an operating biomethane plant's data every ten minutes. The plant is run by the developer our
founder part-owns. The twin flags abnormal conditions, diagnoses their likely causes and writes the operating reports. Operators ask what-if questions across every lever
within the plant's limits. Agents trace losses to their physical cause and confirm the finding with a field trial.

![The twin's model of a two-stage gas membrane upgrading train, with its explanation of each stage](assets/twin-membranes.jpg)

*The twin explains its own equipment: two membrane stages that take carbon dioxide out of the gas, drawn as built
from the plant's records.*

Each refit on operating data sharpens the models that design the next plant. Expansion studies on an operating
plant are sized from what its equipment actually does.

![A screw compressor cutaway explainer from the twin, beside a trend from the plant's operating data](assets/operations.jpg)

*Inside the twin: how the feed-gas compressor works, and a trend from the plant's operating data.*

### An existing plant, onboarded from its records

Give the agents a plant's drawings, datasheets and operating records. They build its engineering home: a source
register, the design basis as recorded, extracted P&ID content and an as-built block flow diagram to check against
the plant.

### The work around the engineering

Agents review a tender and return a go or no-go recommendation with pre-bid queries. They review another engineer's
design against its basis. They can turn an issued package into a construction schedule with Monte Carlo finish dates
built on real vendor lead times, and into ranked RFQ packages.

![Two charts of simulated finish dates: a histogram by week and the chance of finishing by each month](assets/finish-dates.png)

*A finish date as a range, not a promise: 5,000 simulated schedules for one plant, in months after notice to proceed.*

They build interactive explainers for the equipment we specify.

![An interactive explainer for an agitated thin-film dryer, showing the liquor turning to powder down the heated wall](assets/explainer-dryer.jpg)

*An equipment explainer: how an agitated thin-film dryer turns liquor into powder down its heated wall.*

## How the work compounds

Every owner decision becomes a house rule enforced in shared code, so the next project inherits it. A second model
from a different vendor reviews engineering changes before they land. A defect found on one project is fixed for all of
them, and a pinned project adopts the fix deliberately.

[![A frame from our film: ten layers of a calibrated biogas upgrading model, from the as-built drawing to the next train's sizing](assets/film-calibrate.jpg)](https://puranwater.com/)

*Model. Calibrate. Design the next. A frame from [our film](https://puranwater.com/).*

## Public engineering tools

Open-source engineering libraries, adapted for PuranOS as MCP servers by Puran Water and free to use with any MCP client. The methods belong to the projects credited in each row. They return numbers and structured
evidence; your agent writes the explanation.

| Repository | Use it for | Built on |
| --- | --- | --- |
| [fluids-mcp](https://github.com/puran-water/fluids-mcp) | Pipe flow, pipe and valve sizing, fluid properties and bounded sweeps. | [fluids](https://github.com/CalebBell/fluids) and [thermo](https://github.com/CalebBell/thermo) by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [heat-transfer-mcp](https://github.com/puran-water/heat-transfer-mcp) | Heat exchangers, air cooling, heat loss, insulation and thermal properties. | [ht](https://github.com/CalebBell/ht), fluids, thermo and chemicals by [Caleb Bell](https://github.com/CalebBell); [CoolProp](https://github.com/CoolProp/CoolProp) |
| [water-chemistry-mcp](https://github.com/puran-water/water-chemistry-mcp) | PHREEQC speciation, mixing, saturation and chemical-dosing screens. | [PHREEQC](https://www.usgs.gov/software/phreeqc-version-3) (USGS) through [PhreeqPython](https://github.com/Vitens/phreeqpython) (Vitens) |
| [corrosion-engineering-mcp](https://github.com/puran-water/corrosion-engineering-mcp) | Corrosion chemistry and model-specific screening with applicability limits. | [U.S. Naval Research Laboratory corrosion models](https://github.com/USNavalResearchLaboratory/corrosion-modeling-applications), [norsokm506](https://github.com/dungnguyen2/norsokm506), PHREEQC |
| [qsdsan-engine-mcp](https://github.com/puran-water/qsdsan-engine-mcp) | Dynamic treatment-process simulation with numerical time series. | [QSDsan](https://github.com/QSD-Group/QSDsan) (Quantitative Sustainable Design Group) and [BioSTEAM](https://github.com/BioSTEAMDevelopmentGroup/biosteam) |
| [watertap-engine-mcp](https://github.com/puran-water/watertap-engine-mcp) | Steady-state WaterTAP, IDAES and Pyomo flowsheets with solver diagnostics. | [WaterTAP](https://github.com/watertap-org/watertap), [IDAES](https://github.com/IDAES/idaes-pse) and [Pyomo](https://github.com/Pyomo/pyomo) |
| [autocad-mcp](https://github.com/puran-water/autocad-mcp) | AutoCAD LT 2024+ automation, full AutoCAD support awaiting its first field run, and a headless DXF backend. Contributions welcome. | Puran Water's own code; headless backend on [ezdxf](https://github.com/mozman/ezdxf) |

The engine servers were last updated from PuranOS on December 18, 2026. Each README gives the install command, client configuration,
known issues and licences.

## Work with us

Bring a design basis, a vendor offer or an operating problem, and leave with the answer.

[Book a call](https://calendar.app.google/M1jzSdCB51sYiWux6) · [Ask us through your agent](https://puranwater.com/#mcp) · [puranwater.com](https://puranwater.com/)
