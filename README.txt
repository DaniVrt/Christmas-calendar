CHRISTMAS ADVENT CALENDAR

Open index.html in any browser to see it. Add #peek to the address to unlock every door for a preview.

HOW TO EDIT
Open index.html in a text editor (Notepad, TextEdit, VS Code). Everything you change is at the top of the <script>, between the lines:
  "Everything you edit lives here"  and  "End of the editable part"

1. CONFIG: her name (to), your name (from), the first day (start, as YYYY-MM-DD).
   One door per day after the start date, one per entry in GIFTS.
2. GIFTS: one entry per door, in order. Types:
   note    {type:"note", title:"...", text:"First paragraph.\n\nSecond paragraph."}
   coupon  {type:"coupon", title:"...", what:"One movie night", valid:"Any evening", fine:"Small print"}
   riddle  {type:"riddle", title:"...", q:"Question?", a:"Answer"}
   photo   {type:"photo", title:"...", image:"photos/day14.jpg", caption:"..."}
   link    {type:"link", title:"...", text:"...", url:"https://...", label:"Play it"}
   Delete  sample:true  from each gift you have replaced (it shows a "placeholder" label).
3. PHOTOS: put image files in the photos folder and use the path, e.g. photos/day14.jpg.

SENDING IT
The calendar needs its files kept together (index.html plus the photos folder).
Host the folder on any static host (Netlify Drop, GitHub Pages) and send her the link,
or ask Claude to publish your finished version and share the link from claude.ai.
