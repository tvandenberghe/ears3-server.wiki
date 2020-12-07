# Guide on creating the EARS datagrams
The specific format is provided in the readme page. Each vessel operator implemented different solutions.
## RBINS (Belgica)
Acquisition stored in custom database. Datastreams are sent to a HP-UX server from several devices and read by a FORTRAN program, which takes care of the database storage, QC etc. This FORTRAN Program has been extended so it can write the EARS datagram and put it on the network for the EARS server to read it. The EARS server is a dedicated server running Ubuntu 16 with 8 GB RAM and 500 GB of disk space.

## CSIC (Sarmiento de Gamboa, Hesperides, Garcia del Cid)

More information here: [POS4MI.pdf](https://github.com/tvandenberghe/ears3-server/blob/master/documentation/POS4MI.pdf)
