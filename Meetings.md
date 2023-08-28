## Call Notes - Monday, August 27th
### Attendees
Jakob, Thomas and Bitcoin3us

### Notes
Bounty: Thomas has been awarded Bounty #2 for his extensive work developing the code to take the LP experience from a prototype to production ready design 👏👏👏

Funding: ACTION: Bitcoin3us to draft OpenSats funding application.

ACTION: Jakob to explore opportunities to work with Galoy for Adopting Bitcoin workshops in El Salvador.

Build Page Updates: ACTION: Bitcoin3u to add pertinent disclaimers, warnings and cautions to LP website build page.

Battery: During development testing battery life has been found to drain during certain conditions, such as difficulty connecting to wifi (the device currently keeps trying), and communicating with the LNBits server (when the device successfully connects to LNbits, but does not receive a reply). Solutions discussed include employing a watchdog feature, and smarter sleep functionality. ACTION: Thomas to file GitHub issues for high priority bugs.

Calculations performed based on the [Recommended battery](https://www.aliexpress.com/item/4000298457189.html) (900 mAh) indicate approximately 6 months of usage with updates set to 6 hourly intervals.

Thomas described how the power source detection feature he developed can be utilised to vary the refresh rate of the device enabling near instant display of received zaps when powered by USB, and battery-strength-dependent updates when powered by battery.

Shake2Update: The adjacent pin numbers' 32 and 3v3 have been assigned for the Shake2Update feature. ACTION: Bitcoin3us to test this feature with three vibration sensors of varying sensitivities.

LNbits Boltz Extension: It was decided to provide instructions for users who wish to take advantage of the Boltz extension for auto lightning -> onchain transactions. ACTION: Bitcoin3us to add to build page.

Wifi Antenna: Incorporating an optional antenna could reduce power consumption, while enhancing connectivity. ACTION: Thomas to explore solutions to recommend.

DEPG0266BN Display ePaper Boards: These boards are more expensive and offer no additional utility compared with the DEPG0213BN screen board. A few development boards exist amongst the development team and these can be used with minimal code changes.

LILLYgo Advice:
Only two boards can be ordered direct from the LILLYGO store and six from Alibaba. ACTION: Bitcoin3us to check supply chain status, device CE mark status, USB-C request for T5 V2.3.1 board.

GitHub Wiki Buildout:
Include two new pages. A Meetings' page with past meeting notes and future meeting agendas, and a Features's page with current features and a wish list for future features.

Wish List: Additional web installer configurable options including:
A set-rotation feature, so the board can be mounted landscape in either orientation (90 deg, or 270 deg).
A wake-up time interval setting (default set to 6 hours).

Support Page: Website to include a dedication "Support" page where visitors can support the project via various methods such as with social awareness, hands-on help, and donations via a tip-jar / LNPay.

Going forward, meeting agendas and notes will be housed on the "Meeting Wiki" for ease of communication and greater transparency.

Project Branding: “LightningPiggy” or “Lightning Piggy”? There were no strong feelings either way. ACTION: Bitcoin3us to consult the Bitcoin Design Guide team for branding advice.

Alternative Editions: The LP concept can be carried over to serve alternative use cases with minimal adjustments, only limited by one's imagination. Jakob proposed developing a "Wall Edition" by incorporating the board and screen in a picture frame for hanging.

***

## Call Notes - Monday, August 7th
### Attendees
Jakob, Thomas and Bitcoin3us

### Notes

Roadmap: A copy of the roadmap will be published online (website and social). A staging area where we can collaborate with regards to content going online has been added to the [LP GitHub page](https://github.com/LightningPiggy/lightning-piggy/wiki)
Said roadmap is [here](https://github.com/LightningPiggy/lightning-piggy/wiki/Roadmap)

Please feel free to review/comment/edit this, and future docs, as you see fit.

LP Workshop Opportunity for Adopting Bitcoin in El Salvador: @Bitcoin3us to apply [here](https://talks.adoptingbitcoin.org/adopting-bitcoin-2023/submit)

Hardware: The room for creativity is wide-open with several 3D printed shells on thingiverse that can be modified to house a lilygo board. FreeCAD has been added to the list of ‘build in public’ tools [here](https://github.com/LightningPiggy/lightning-piggy/wiki/Guiding-Principles)

Software: Thomas is making good progress on the second bounty and has refactored the code and adapted it for the new board and 2.13 inch screen, as well as introducing several functional improvements including: layout, fonts, logos, and payment message processing. He has also been developing server-side php scripts for the sharing of *opt-in* usage information and approximate location metrics in return for on-piggy software version update notifications. One particularly interesting anonymous  global usage metric would be the “total sats saved”. The latest code is availed [here](https://github.com/LightningPiggy/lightning-piggy/tree/master) for testing.

Website & Online: Pertinent information contained in the shared Google docs will be consolidated and moved across to the Github LP wiki where applicable. ACTION: Bitcoin3us
Furthermore, the following new pages are to be added to the website:
 ⁃ Credits: Core team, Contributors, Sponsors, Partners
 ⁃ Principles: Mission, Vision, FOSS, Build in public.
 ⁃ Similar “Bitcoin kids” FOSS resources.

Finances: ACTION: Bitcoin3us to apply for Education in Bitcoin Communities grant from [Blink](https://geyser.fund/grants/5)

As soon as we’re happy that the MVP LP and associated resources are ready for prime-time, there will be many opportunities to pitch the project. The following platforms would be worth approaching to get the word out: Bitcoin Review Podcast, Bitcoin Brazil, No BS Bitcoin etc.

Next meeting: Same day and time next week (Monday, 15:00 CET).