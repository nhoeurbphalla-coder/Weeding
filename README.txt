RANGSEY & VINDA – E-INVITATION PACKAGE
=======================================
index.html   the invitation (what guests see)
guests.html  your private tool – paste guest names, get one personal link per guest
(photos are already inside index.html)

STEP 1 – Fill in your details
  Open index.html in Notepad (or any text editor). At the top of the script you will find
  "EDIT YOUR WEDDING DETAILS HERE":
     time, venue, address, mapUrl, dressCode, programme, rsvp (telegram / whatsapp / phone), music
  Leave a line '' (empty) and it is simply hidden.
  If you fill rsvp.telegram / whatsapp / phone, the guest gets buttons "I will attend" / "Can't make it"
  that open a chat to you with a ready message that already contains the guest's name.

STEP 2 – Put the folder online  (guests need a web address)
  Easiest: go to https://app.netlify.com/drop and drag this whole folder in. You get a link in seconds.
  Or: GitHub > new repository > upload index.html + guests.html > Settings > Pages > Deploy from branch.
  Your invitation address will look like  https://your-site.netlify.app/index.html

STEP 3 – Make guest links
  Open  https://your-site.netlify.app/guests.html   (keep this address to yourself)
  Paste your guests, one per line.  Optional number of seats:   Sokha Chan | 2
  Click "Generate links" – then send each guest their own link by Telegram / WhatsApp / SMS,
  or copy the message and paste it into Messenger / Facebook / Line. You can also download a CSV.

HOW IT WORKS
  The guest's name is carried in the link:   index.html?to=Sokha%20Chan&pax=2
  A link without a name still works and says "Dear Guest".
  Photo previews in chat apps show the same generic title for everybody (the name appears once the link is opened).
