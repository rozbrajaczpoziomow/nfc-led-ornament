# NFC card/ornament/LED chaser

*untested* and my first bigger hardware project.  
3-project combo made as part of an Advent calendar.  

### Functionality
With no external power, this functions as an NFC card with an LED that lights up whenever its used.

With external 5V power, this still functions as an NFC card, though with better Tx power, and an LED chaser in an infinity-esque pattern that is active when the NFC chip detects an NFC field nearby.

at least, in theory. I never tested any of this ;p

### Images
![Schematic](schematic.png)  
![Front PCB side](front.png)  
![Back PCB side](back.png)  

### Cost (per JLCPCB)
As this is a 2-layer PCB (LEDs + NFC functionality on one side, everything else on the other to make the front look nicer), you can't get Economic PCB assembly for both sides, so this comes out a bit expensive:  
![PCB and Standard PCBA cost](dual-layer%20assembly%20cost.png)  

However, if you want to just get the back-side assembled (which has way more components), and do front-side assembly+component sourcing yourself, it comes out to ~half the price:  
![PCB and Back-side economic PCBA cost](back-side%20assembly%20cost.png)

Here's a full correct JLCPCB component BOM, as they do a pretty bad job matching the ICs:  
![Fully matched JLCPCB BOM](fully%20matched%20JLCPCB%20bom.png)  

Gerbers, BOM+positions are in `production/`, with a manually-matched back-side BOM also there.  
