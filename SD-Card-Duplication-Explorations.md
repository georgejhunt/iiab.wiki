## Initial Proposal:
1. Dupping requires src and dest to be data, rather than being open as running filesystem.
2. Curating -- dubbing (adding and subtracting content) is best done via IIAB, and Tim's admin console.
3. Windows laptops are the norm (age range 2005-2018), and the target platform.
4. Hard disk sizes in the 2005 time frame were 320GB (and may not have 128GB free today) -- therefore might require USB adapter for SD card (0)
5. Skill sets preclude terminal interactive solutions (preferable -- menu driven similar to raspi-config).
6. A solution we provide should run on any x86 machine (legacy and EFI loaders)
7. We should verify that dest is large enough before attempt to copy.
8. We should minify/truncate to a size that is just small enough to accommodate smallest SD automatically,  (removes the expand step).
9. Our dupping solution should use gettext to adapt the menus to proper language.
10. If possible, the driving script should run on rpi headless, and with connected keyboard and monitor (but only if it does not add too much complexity).
11. If possible, the minify function should permit downgrade to 64GB and 32GB SD cards.
12. This dupping script/function should be part of the IIAB base.
## Respones to Initial Proposal
1. Adam says dupping == dubbing -- same thing
1. A takes issue with #2, claiming that etcher.io GUI is similar to adding content -- though constitutes a separate/larger challenge with interactive-not-batch workflow/GUI questions.
1. A thinks most hard disks on TLC's laptops will have 128GB free space -- laptops newer than 2005 
1. A suggests vnc from windows machine to a GUI on the rpi.
1. A thinks that English is suficient for current customers
1. A seems to really be pushing Etcher. I wonder what benefits he sees that I do not. Much of their code is written in javascript, and introduces a lot of complexity. In linux, some error checking, and a simple "dd" is all that we really need. And Etcher needs to be specially crafted for each base operating system, rather than a one size fits all (that tiny core provides)
1. Tim thinks older (2005) machines may be 32bit -- suggests that our solution should be 32big --requires less memory also.
1. Tim asks whether script runs on rpi or windows. I was hoping that tiny core solution would run at either.
1. Tim thinks the SD copy function belongs in iiab-factory
1. Tim responds http://www.imgburn.com/ could also be a model -- my quick browse suggests that it is mostly aboout CD's and DVD's -- not much about SD's and MMC's.
1. Tim wants device to device rather than device->image->new device.  I agree
1. Tim wants rpi to be a client drive. I think nfs does that, but when I google, what surfaces is Samba, which my experience says can become complicated in a hurry. see https://blogs.msdn.microsoft.com/saponsqlserver/2011/02/03/installation-configuration-of-windows-nfs-client-to-enable-windows-to-mount-a-unix-file-system/

 

