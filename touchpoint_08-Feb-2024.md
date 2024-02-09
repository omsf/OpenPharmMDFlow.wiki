### Agenda
1. Housekeeping and review TODO (15 mins)
1. Review project board (30 mins)
1. Plan next week (15 mins)

### Attendees
1. Mike
1. Stephen
1. Amjad
1. Cameron

### Meeting notes
* Cameron added the cif files for testing the cif reader
* CIF reader would return an openFF topology. We will then test the output of the reader by building a super cell and checking if the minimized energy is comparable for different input cif file formats for the same crystal structure
* We realized that [QUantum mechanical BEspoke (QUBE) force field FF](https://blogs.ncl.ac.uk/danielcole/qube-force-field/) may not be exactly ported into [openFF Bespoke Fit](https://docs.openforcefield.org/projects/bespokefit/en/latest/users/theory.html). Mike will look into the differences.
* Mike has not been able to write any code yet, but is more free now to start coding

### Action Items
1. Accept Github invite - Mike, Ankit
1. Create a new user story for Bespoke FF integration with OpenFE workflow - Yilin, Kaushik
1. Remove link to BMS git from readme - Stephen 