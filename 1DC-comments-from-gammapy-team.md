# What is this?

We plan to gather issues and comments we notice with the CTA 1DC dataset here, and then submit them to https://forge.in2p3.fr/projects/data-challenge-1-dc-1/boards and for the close-out document, with the goal of getting better data in 2DC and in the future from CTA.

# EVENTS

1. The DETX / DETY columns are useless, can be easily computed from RA / DEC. 20% extra filesize for no gain.

# IRFs

1. CTA will have per-run IRFs. Distributing only a CALDB isn't realistic. We should distribute per-run IRFs so that it becomes clear to people that work on IRFs (smaller size for a given precision) is needed.
1. hdu='BACKGROUND' column name is BGD instead of BKG
1. hdu='BACKGROUND' data units are 1/s/MeV/sr are unrecognised

# Index files

There are two sets of index files. Either index files aren't needed, then they shouldn't be distributed. Or the format should be standardised.

# Observation pattern

1. AGNs are all on-centered --> no spectra possible
Christoph already complained about this here: https://forge.in2p3.fr/boards/242/topics/2029

# XML model files