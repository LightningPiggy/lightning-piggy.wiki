## Call Notes - Monday, December 5th

### Attendees
Jakob, Thomas and Richard

### Notes

El Salvador Trip Debrief: Jake and Richard provided a debrief of the El Salvador Mi Premier Bitcoin ‘un-conference’ and Adopting Bitcoin workshops.

Mi Premier Bitcoin UnConference feedback: New connections were established with respect to other bitcoin for kids education projects reference [econokidz.com](http://econokidz.com/) (Ian Foster), and the UK Sovereign Student Project that brings bitcoin education to secondary schools in the UK (Huxley).

Potential investor meeting: Founders of a new exchange based in the US (name kept private) showed a strong interest in the project.  The company wants to encourage bitcoin usage for the whole family, and they would like to offer clients with the devices as part of their service offering. A separate meeting needs to take place with the core team to decide how it wishes to engage with potential corporate clients.

HopeHouse meeting: A meeting took place with two of the founders. There is Interest to acquire 100 units for possible use as graduation awards. ACTION: Core team to provide a quotation.

Unit pricing & Sales in USD for reference: 55 Assembly | 40 SBC | 18 Case | 10 battery
Piggy POS link used: https://btcpay0.voltageapp.io/apps/hvm8yX149GyDtGgBN2xq4Q4m8Av/pos
ACTION: Jake to check and confirm sales numbers. COMPLETE

Madeira Conference - March 1-3, 2023
The event will be family friendly, with a kids zone and free tickets for under 16s.
ACTION: RT to seek advice from Ben Arc with regards to having a build area at the conference and tickets for speakers. COMPLETE
Include a daily competition (drawing/building) for in return for raising awareness of the project.

Bug Bounty: “From Production to Performance” Update
Separate bounties will be applied to the following key software bugs/enhancements:

1. Battery drain issue https://github.com/LightningPiggy/lightning-piggy/issues/1
2. Awake mode and smart sleep duration https://github.com/LightningPiggy/lightning-piggy/issues/2
3. Piggy sleeping Zzzzz indicator https://github.com/LightningPiggy/lightning-piggy/issues/3
4. Generic notification code https://github.com/LightningPiggy/lightning-piggy/issues/5

Note issue #4 listed on LP github will be integrated with a future ‘multiple screens’ option enhancement.
ACTION: RT to price the bounties and garner external industry support to boost them.
Consider listing the bounties on: https://bitcoinbounties.org/
Reference: https://github.com/LightningPiggy/lightning-piggy/issues

Dedicated LNBits Server
The core team needs to consider how to best structure having an optional, but dedicated, LP server instance, what LSP setup to deploy (such as Voltage - post meeting note Nodeless is no longer operational), and how we can balance the risks against having a new value stream to fund the project. Target the Madeira conference to have something in place.

Multiple Screen Future Feature Idea
Here’s a list of screen options, which could be selected and customised during configuration:
* Home Screen (Sat balance and recent transactions)
* Savings Screen (Sat balance and percentage progress to a number of saving goals)
* Purchasing Power (Sat balance, fiat balance and purchasing power in chosen units, such as ice creams, skateboards, dolls, or books etc)
* Quotes (Sat balance & Quotes) - Loan Rookie (staring point)
* Status and Update screen with QR code link to update advice https://github.com/LightningPiggy/lightning-piggy/issues/4

***

## Call Notes - Monday, September 11th

### Attendees
Thomas and Richard

### Notes

Build and configuration process simplification: Thomas has had an idea about how the existing MVP build process can be significantly improved for mass market take-up. The existing development board configuration and web installation process is fine for technically competent builders and group leaders, but it could be a challenge for the average person. A very quick summary of the proposal involves LILYGO pre-installing code which has been modified to include two additional functions:
1) It automatically boots-up as a hotspot and asks the user for wifi configuration settings via a landing page.
2) It automatically connects to an LNBit’s server selected by the user and configures the necessary settings displaying a QR code and webpage link to the LNBit’s wallet. This QR code and link would double up as a backup opportunity for the wallet.

These two functions could be advertised as a bounty.
It was decided the existing web-installer build method would be maintained until a point when the it can be safely superseded.
ACTION: Thomas to outline the proposed build and configuration simplification schemes and requirements. 

Licence: A brief discussion took place about which open source licence is most suited to the project. Thomas suggested the GNU Lesser General Public License is worth considering, but would best be checked against other more more recently updated alternatives.
ACTION: Richard to compare options including: MIT, Apache, and GNU GPL.

Product Certification markings: Not all LILYGO boards have CE and FCC ID logos which are required for the sale of goods in their EEA and US respectively.
ACTION: Richard to include this requirement in the next LILYGO board order quotation request.

New feature voting: Following a number of different feature request in recent weeks Richard suggested it would be good to enter them with their associated development costs (bounty or assignment based) denominated in sats, so that users can use sats as a voting mechanism to decide which ones are implemented. This may be possible using Geyser.fund, where each particular feature request is linked to a GitHub issue assigned with a feature request tag.
ACTION: Richard to check the suitability of this mechanism and workflow.

El Salvador workshops: Thomas kindly offered to provide remote technical support to Jakob and Richard who will be leading the workshop sessions in El Salvador in November.

***

## Call Notes - Monday, August 27th
### Attendees
Jakob, Thomas and Richard

### Notes
Bounty: Thomas has been awarded Bounty #2 for his extensive work developing the code to take the LP experience from a prototype to production ready design 👏👏👏

Funding: ACTION: Richard to draft OpenSats funding application.

ACTION: Jakob to explore opportunities to work with Galoy for Adopting Bitcoin workshops in El Salvador.

Build Page Updates: ACTION: Richard to add pertinent disclaimers, warnings and cautions to LP website build page.

Battery: During development testing battery life has been found to drain during certain conditions, such as difficulty connecting to wifi (the device currently keeps trying), and communicating with the LNBits server (when the device successfully connects to LNbits, but does not receive a reply). Solutions discussed include employing a watchdog feature, and smarter sleep functionality. ACTION: Thomas to file GitHub issues for high priority bugs.

Calculations performed based on the [Recommended battery](https://www.aliexpress.com/item/4000298457189.html) (900 mAh) indicate approximately 6 months of usage with updates set to 6 hourly intervals.

Thomas described how the power source detection feature he developed can be utilised to vary the refresh rate of the device enabling near instant display of received zaps when powered by USB, and battery-strength-dependent updates when powered by battery.

Shake2Update: The adjacent pin numbers' 32 and 3v3 have been assigned for the Shake2Update feature. ACTION: Richard to test this feature with three vibration sensors of varying sensitivities.

LNbits Boltz Extension: It was decided to provide instructions for users who wish to take advantage of the Boltz extension for auto lightning -> onchain transactions. ACTION: Richard to add to build page.

Wifi Antenna: Incorporating an optional antenna could reduce power consumption, while enhancing connectivity. ACTION: Thomas to explore solutions to recommend.

DEPG0266BN Display ePaper Boards: These boards are more expensive and offer no additional utility compared with the DEPG0213BN screen board. A few development boards exist amongst the development team and these can be used with minimal code changes.

LILLYgo Advice:
Only two boards can be ordered direct from the LILLYGO store and six from Alibaba. ACTION: Richard to check supply chain status, device CE mark status, USB-C request for T5 V2.3.1 board.

GitHub Wiki Buildout:
Include two new pages. A Meetings' page with past meeting notes and future meeting agendas, and a Features's page with current features and a wish list for future features.

Wish List: Additional web installer configurable options including:
A set-rotation feature, so the board can be mounted landscape in either orientation (90 deg, or 270 deg).
A wake-up time interval setting (default set to 6 hours).

Support Page: Website to include a dedication "Support" page where visitors can support the project via various methods such as with social awareness, hands-on help, and donations via a tip-jar / LNPay.

Going forward, meeting agendas and notes will be housed on the "Meeting Wiki" for ease of communication and greater transparency.

Project Branding: “LightningPiggy” or “Lightning Piggy”? There were no strong feelings either way. ACTION: Richard to consult the Bitcoin Design Guide team for branding advice.

Alternative Editions: The LP concept can be carried over to serve alternative use cases with minimal adjustments, only limited by one's imagination. Jakob proposed developing a "Wall Edition" by incorporating the board and screen in a picture frame for hanging.

***

## Call Notes - Monday, August 7th
### Attendees
Jakob, Thomas and Richard

### Notes

Roadmap: A copy of the roadmap will be published online (website and social). A staging area where we can collaborate with regards to content going online has been added to the [LP GitHub page](https://github.com/LightningPiggy/lightning-piggy/wiki)
Said roadmap is [here](https://github.com/LightningPiggy/lightning-piggy/wiki/Roadmap)

Please feel free to review/comment/edit this, and future docs, as you see fit.

LP Workshop Opportunity for Adopting Bitcoin in El Salvador: Richard to apply [here](https://talks.adoptingbitcoin.org/adopting-bitcoin-2023/submit)

Hardware: The room for creativity is wide-open with several 3D printed shells on thingiverse that can be modified to house a lilygo board. FreeCAD has been added to the list of ‘build in public’ tools [here](https://github.com/LightningPiggy/lightning-piggy/wiki/Guiding-Principles)

Software: Thomas is making good progress on the second bounty and has refactored the code and adapted it for the new board and 2.13 inch screen, as well as introducing several functional improvements including: layout, fonts, logos, and payment message processing. He has also been developing server-side php scripts for the sharing of *opt-in* usage information and approximate location metrics in return for on-piggy software version update notifications. One particularly interesting anonymous  global usage metric would be the “total sats saved”. The latest code is availed [here](https://github.com/LightningPiggy/lightning-piggy/tree/master) for testing.

Website & Online: Pertinent information contained in the shared Google docs will be consolidated and moved across to the Github LP wiki where applicable. ACTION: Richard
Furthermore, the following new pages are to be added to the website:
 ⁃ Credits: Core team, Contributors, Sponsors, Partners
 ⁃ Principles: Mission, Vision, FOSS, Build in public.
 ⁃ Similar “Bitcoin kids” FOSS resources.

Finances: ACTION: Richard to apply for Education in Bitcoin Communities grant from [Blink](https://geyser.fund/grants/5)

As soon as we’re happy that the MVP LP and associated resources are ready for prime-time, there will be many opportunities to pitch the project. The following platforms would be worth approaching to get the word out: Bitcoin Review Podcast, Bitcoin Brazil, No BS Bitcoin etc.

Next meeting: Same day and time next week (Monday, 15:00 CET).