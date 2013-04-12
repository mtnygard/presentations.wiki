## Abstract

This is either a one-hour talk with three models, or three short talks split up.

### Request Path Mapping

Big companies can create really big software disasters. Some of the worst commercial failures have come from undersized production systems. Millions of dollars get thrown into hardware at the last minute. Just moving to the cloud doesn't help. It lets you get the (virtual) hardware in place faster, but you still might spend a lot more than you expect for capacity. This session will present a technique for analyzing your system's capacity--either during development or as you contemplate changes. Using these techniques could save you a lot of embarrassing downtime and your company a lot of money.

### Interface Shapes

We draw diagrams with boxes and arrows, and focus on the boxes. But when you squint hard at the arrows, you realize that is where all the complexity and risk really lies. Those little arrows often balloon out into multiple systems, feeds, pushes & pulls, schedules and batches.

Interface Shapes offer a diagrammatic technique for depicting the real nature of these humble arrows. A boxes-and-arrows view doesn't tell you anything about the non-functional characteristics of the interface, but Interface Shapes show it at a glance.

### Reliability Graphs

When we build redundant systems, we usually make some simplifying assumptions: all servers act like identical independent devices (IIDs), failover always works, and one survivor is enough to power the whole site. Not one of these assumptions are true!

This session presents a simple, graph-based technique to account for a certain surviving capacity, and failovers that don't work. With it, we can estimate the maximum expected availability of any system.