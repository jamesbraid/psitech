# Public sources

Public documents this workspace reads, by title and public URL only. Nothing here is a copy. A claim that rests on one of them cites it by title, revision and page in the owning page.

## The board

- RAD4 Owner's Guide, software revision 1.3, 15 November 1997 (PsiTech): https://archive.org/details/psitech-rad4-owners-guide
- RAD4C-KM Graphics Head product sheet, publication RAD4-DS-1099, October 1999 (PsiTech): http://www.psitech.com/RAD4C-KM_10-99.pdf (archived copy: https://web.archive.org/web/20050517102816id_/http://www.psitech.com/RAD4C-KM_10-99.pdf)
- PsiTech RAD4C-KM product page, psitech.com, Wayback Machine capture of 1 November 2000 (the same site's home, products, what's new and support pages, captured between February and May 2000, were searched for the bounded negative on chip names): https://web.archive.org/web/20001101191144id_/http://www.psitech.com/rad4.htm
- RAD1 Graphics Head product sheet, publication RAD1-DS-1099 (PsiTech): http://www.psitech.com/RAD1_10-99.pdf (archived copy: https://web.archive.org/web/20040613072434id_/http://www.psitech.com/RAD1_10-99.pdf)

## Parts on the board

- PCI 9060 Data Sheet, version 1.2, December 1995 (PLX Technology): https://www.farnell.com/datasheets/390078.pdf
- PCI 9054 Data Book, version 1.0, 1998 (PLX Technology; register-compatible family, cross-check only): https://www.nikhef.nl/~peterj/datasheets/9054db-1C.pdf
- RGB561 Architecture, preliminary revision 1.1, 23 January 1995 (IBM Microelectronics): https://datasheet4u.com/pdf/499389/RGB561.pdf
- 93AA46/93LC46/93C46 1K Microwire serial EEPROM, DS21749H (Microchip Technology): https://ww1.microchip.com/downloads/en/DeviceDoc/21749H.pdf
- SCC68681 Dual asynchronous receiver/transmitter, product data, 6 April 2004 (Philips Semiconductors, for the RAD4-KM controller's register layout): https://www.nxp.com/docs/en/data-sheet/SCC68681.pdf

## PCI class codes

- Linux `include/linux/pci_ids.h` (public class names: `PCI_CLASS_DISPLAY_VGA` 0x0300, `PCI_CLASS_DISPLAY_OTHER` 0x0380; read 10 December 2026, master): https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/pci_ids.h

## The RAD1's chip and software

- xf86-video-glint, `src/glint_regs.h` (X.Org; public names of the Permedia 2 and Permedia 2V registers; revision c8b440e96b76): https://gitlab.freedesktop.org/xorg/driver/xf86-video-glint
- Linux `drivers/video/fbdev/pm2fb.c` and `include/video/permedia2.h` (public Permedia 2 register offsets, PCI resources and PCI identities; revision db2ddb871435): https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
- IRIX 6.5.30 release notes, `usr/relnotes/eoe/ch4` of the Installation Tools and Overlays (SGI; the fixed-bug line for the RAD1 and QLogic SCSI conflict): shipped in the IRIX 6.5.30 media, no public URL
- Usenet, comp.sys.sgi.marketplace and comp.sys.sgi.hardware, held as archived messages: "Did this graphic card part for Origin 200 have?", 16 December 1999 (PsiTech's 1 September 1999 RAD1 price press release reposted), news:83aktl$c4k$1@plonk.apk.net; "Re: origin 200 monitor card", 16 July 2002, news:ah0pj3$fcg$2@newsread1.arcor-online.net and news:191C91BDFE8ED411B84400805FBE794C275279DA@pfs21.ex.nus.edu.sg; "Re: Origin200 + PCI Video Option", 20 February 2004, news:c15oda$1f6nou$1@ID-102180.news.uni-berlin.de
