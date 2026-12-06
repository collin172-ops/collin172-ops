# Collin Shumway

Independent iOS developer and hardware researcher. I build outdoor mapping tools and investigate embedded Linux devices. I publish iPhone and iPad apps under my own name. [Collin Shumway on the App Store](https://apps.apple.com/us/developer/collin-shumway/id6840501108)

## Motoqua · iOS development

I built and shipped Motoqua for iPhone and iPad. It brings terrain, parcel boundaries, offline maps and GPS tracks into one place. I work in Swift and SwiftUI, with MapKit for the online map and MapLibre for Topo and saved maps. In a warm-cache Simulator benchmark, I cut the median time to the first map callback from 1.296 s to 0.646 s. [Engineering case study](https://github.com/collin172-ops/motoqua-engineering) · [App Store](https://apps.apple.com/us/app/motoqua/id6840501106)

## Q1000K · Hardware research

I investigated how much RAM Linux could use on my Q1000K. After correcting the memory configuration, I verified that Linux recognized 1 GiB on my unit. A 640 MiB working set passed four memory-pattern tests with zero errors and swap disabled. I published the patch, cleaned boot logs and test conditions so others can examine the finding. [Read the Q1000K investigation](https://github.com/collin172-ops/q1000k-hardware-research)
