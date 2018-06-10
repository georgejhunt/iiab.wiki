## Initial Proposal:
1. Dupping requires src and dest to be data, rather than being open as running filesystem.
1. Curating -- dubbing (adding and subtracting content) is best done via IIAB, and Tim's admin console.
1. Windows laptops are the norm (age range 2005-2018), and the target platform.
1. Hard disk sizes in the 2005 time frame were 320GB (and may not have 128GB free today) -- therefore might require USB adapter for SD card (0)
1. Skill sets preclude terminal interactive solutions (preferable -- menu driven similar to raspi-config).
1. A solution we provide should run on any x86 machine (legacy and EFI loaders)
1. We should verify that dest is large enough before attempt to copy.
1. We should minify/truncate to a size that is just small enough to accommodate smallest SD automatically,  (removes the expand step).
1. Our dupping solution should use gettext to adapt the menus to proper language.
1. If possible, the driving script should run on rpi headless, and with connected keyboard and monitor (but only if it does not add too much complexity).
1. If possible, the minify function should permit downgrade to 64GB and 32GB SD cards.
1. This dupping script/function should be part of the IIAB base.