# claimitkids.com

Website for the **Financial Literacy Awareness Project for trumpaccounts.gov: By the Kids, For the Kids**, a student-led, nonprofit, nonpartisan financial-literacy project by Dave Raman and Diya Raman. Kids help kids, who take the message home so their parents can claim the child's Trump Account at trumpaccounts.gov.

The site is one page (`index.html`) hosted free on GitHub Pages at claimitkids.com.

## How "Together so far" is counted

Total shown = `FAMILIES_CLAIMED` (in index.html) + online slips with **Yes** on question 2, counted **instantly** by our small counter on Hostinger: https://energetic-purple-donkey-79.hostingersite.com/count.php (file `count.php` in that site's `public_html`; the number is stored in `count.txt` next to it). GoatCounter also logs each one as `/slip-yes` for records.

`FAMILIES_CLAIMED` holds only **paper** slips with Yes on question 2 (plus the 2 online slips sent before the instant counter started). Do not add online slips to it, or they will be counted twice. If a test or duplicate online slip gets counted, subtract it from `FAMILIES_CLAIMED`.

## Monthly update (paper slips)

1. Add up the slip counts from every school's faculty sponsor (one combined total, no names).
2. Open `index.html`, find `const FAMILIES_CLAIMED` near the bottom, and set it to the paper total (plus the 1 early online slip).
3. Commit with a message like `March 2027 total: 42`. The site updates in about a minute.

## Rules for this site

- No names, SSNs, emails or account details of any child or family, ever.
- No competition between grades, schools or students. One shared total only.
- Facts must match trumpaccounts.gov. When something changes, update the "Updated" date.
- Always send people to the official site, trumpaccounts.gov, to claim.

## Files

- `index.html`: the whole website
- `claim-it-video.mp4`, `video-poster.jpg`: the "Claim It!" video and its cover picture
- `Parent-Verification-Slip.pdf`: the printable parent slip
- Online slip: the form in `index.html` sends to contact@claimitkids.com through FormSubmit; `thanks.html` is shown after sending. Keep its questions the same as the PDF. Online slips are counted in the same combined total; delete them at the end of the school year.
- `claimitkids-QR.png`: QR code to claimitkids.com
- `ClaimIt-QR-phone.png`: phone-screen QR card to save in Photos and show friends
- `ClaimIt-QR-cards.pdf`: 10 QR mini cards per letter page, to print and cut
- `learn.html`: Money Lab, the animated lessons page (time machine, race, save vs. invest, Rule of 72, quiz)
- `about.html`: About us, why we started (dated facts with sources), who we are, values
- `compare.html`: table comparing Trump Account, 529 plan, custodial account and Roth IRA
- `faq.html`: frequently asked questions (keep answers matching trumpaccounts.gov)
- `contact.html`: Contact us page (email link + form to contact@claimitkids.com)
- `CNAME`: tells GitHub Pages to use claimitkids.com

## Counting families (updated Dec 16)
- "Together so far" on the home page = online parent slip opened + paper slip PDF opened to print (it's a literacy program: looking counts).
- Counted instantly by count.php on Hostinger (energetic-purple-donkey-79.hostingersite.com/count.php), plus the numbers from before it started (OPENS_BEFORE, PDF_BEFORE in index.html).
- Milestones 100, 250, 500, 1,000, 2,500 ... appear automatically.
- The full breakdown (opened, sent, PDF, paper slips submitted, visits, video plays) is for Dave and Diya's printed Project Count Sheet, filled from the GoatCounter dashboard and the paper slips they collect. It is not on the website.

## Money Lab (Dec 16)
- learn.html is now edited directly (customizable time machine and race). The old build_learn.py generator is out of date; do not rerun it.
- pledges.html ("Who pledged?") is built by /home/claude/pages/build_pledges.py (Maya asks, Leo answers; facts checked Dec 17, 2026).
