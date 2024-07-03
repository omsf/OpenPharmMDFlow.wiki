### Agenda
1. Housekeeping and review TODO (15 mins)
1. Review project board (30 mins)
1. Plan next week (15 mins)

### Attendees
1. Mike
1. Stephen
1. Steven
1. Amjad
1. Cameron

### Meeting notes
* The team worked on identifying and resolved two issues with PDBs (unique chain IDs and capping ends). For unique chain IDS, we needed to enable the option in MOE while generating PDB, but the capping required to be run through a gromacs command
* The team decided to avoid the NIST mAb since it has too much experimental info in PDB making the homology model non-standard for martinize. When we tried using Humera structure (from [KEGG](https://www.kegg.jp/entry/D02597)) it was able to coarse grain it. We also decided to add an ML based structure predictor in the pipeline


### Action Items
1. Create a new user story for Bespoke FF integration with OpenFE workflow - Yilin, Kaushik, Stephen (to follow up)
1. Work on the slides - Team
1. Lit review on Martini CG and charge models - Mike
1. Send name of library for antibody structure prediction - Stephen