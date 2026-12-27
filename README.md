<a href="https://vbv.is-a.dev"><img src="assets/dusk/city.svg" width="100%" alt="Vaibhav Rai · Backend developer building AI tools · Open to work"></a>

<p align="center">
  <a href="https://vbv.is-a.dev"><img src="assets/dusk/portfolio.svg" height="34" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/vaibhav-rai-ab6b17270/"><img src="assets/dusk/linkedin.svg" height="34" alt="LinkedIn"></a>
  <a href="https://leetcode.com/u/vbvrai1407/"><img src="assets/dusk/leetcode.svg" height="34" alt="LeetCode"></a>
  <a href="mailto:vbvrai1407@gmail.com"><img src="assets/dusk/email.svg" height="34" alt="Email Vaibhav"></a>
</p>

I’m Vaibhav, a full-stack intern at **Vayux Systems** and an IT student at **Parul University** (B.Tech ’27). I write backend code for work. After hours, I’ve been connecting my job search and code search tools to a chat window on my portfolio.

<img src="assets/dusk/stack.svg" width="100%" alt="Node.js, Express, Python, FastAPI, Redis, MongoDB, MySQL, Docker, GitHub Actions, React, ChromaDB and JavaScript">

## RoleNova · My job search in one email

I used to open the same careers pages every day. Now [RoleNova](https://jobfinder-eight-phi.vercel.app/) checks them for me and sends a ranked shortlist. It’s evaluated **40,000+ postings** so far.

<img src="assets/dusk/digest.svg" width="100%" alt="RoleNova collects listings from career pages, filters out duplicates, ranks matches against my profile and emails a daily digest.">

The tricky part was figuring out which **remote jobs** I could apply for from India. Some companies only hire within the US. I check location restrictions before asking a model to score a role against my profile.

<details>
<summary><b>Follow a listing through the backend</b></summary>

1. The [validator](https://github.com/vbv0507/jobfinder/blob/main/backend/services/pipeline/validationService.js) catches repeat listings within a scrape.
2. The [queue worker](https://github.com/vbv0507/jobfinder/blob/main/backend/services/pipeline/rawQueueService.js) checks each new role against my preferences. If it skips a job, it saves the reason so I can investigate missed matches.
3. The [daily job](https://github.com/vbv0507/jobfinder/blob/main/backend/scripts/run_daily_digest_job.js) processes the queue, checks listings again and sends the email.

</details>

[Open RoleNova ↗](https://jobfinder-eight-phi.vercel.app/) &nbsp; · &nbsp; [Browse the source](https://github.com/vbv0507/jobfinder)

## Two ways to ask about my code

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/vbv0507/RepoSage"><img width="100%" src="assets/dusk/repo.svg" alt="RepoSage · Code search"></a>

**Where would I add an endpoint?**

RepoSage follows imports, checks Git history and links to similar code. On my 18-question test, it went from finding **21% to 53%** of the files I expected.

[Explore RepoSage ↗](https://github.com/vbv0507/RepoSage)

</td>
<td width="50%" valign="top">

<a href="https://vbv.is-a.dev"><img width="100%" src="assets/dusk/spidy.svg" alt="Spidy · Portfolio assistant"></a>

**How does RoleNova rank jobs?**

Ask Spidy on my portfolio. Visitors can ask about my projects. When I sign in, I can also run commands in RoleNova and RepoSage from the same chat.

[Talk to Spidy ↗](https://vbv.is-a.dev)

</td>
</tr>
</table>

<details>
<summary>See the RepoSage workspace</summary>

![Repository indexing, chat and module dependencies in RepoSage](assets/reposage-workspace.png)

</details>

## Where I’ve worked

**Vayux Systems LLP** · Full-stack developer intern · Dec 2026 – present<br>
I work on backend services, performance and deployments.

**Network18** · Backend developer, contract · Aug – Dec 2025<br>
I built REST APIs for multi-device sign-ins, including token rotation, session revocation and role-based permissions. I also tuned MySQL indexes.

## Outside work

I’ve solved **1,000+ problems** across LeetCode, CodeChef and Codeforces. I reached [Knight on LeetCode](https://leetcode.com/u/vbvrai1407/) with a rating of **1,863** and placed **558th worldwide** in CodeChef Starters 227.

<p align="center">
  <b>I’m looking for backend and systems engineering roles.</b><br>
  <a href="mailto:vbvrai1407@gmail.com">vbvrai1407@gmail.com</a>
</p>

<img src="assets/dusk/harbour.svg" width="100%" alt="">
