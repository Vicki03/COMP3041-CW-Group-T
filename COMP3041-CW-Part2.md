# An Ethical Review of Pandai: Children, Data and Learning in a Malaysian EdTech App

**Module:** COMP3041 Professional Ethics  
**Module Convenor:** Dr. Nabil El Ioini  
**Group:** T  

| Name | Student ID |
|---|---|
|Ong Wei Xuan | 20617520|
|Adrian Lee Joon Yin |20611251 |
|Yumna Akif Ali | 20698295|


---

## 1. Introduction

Pandai is a Malaysian learning app, developed by Pandai Education Sdn Bhd, that 
offers curriculum-aligned quizzes, live tuition, an AI study assistant via Ask Pbot 
and gamified rewards to students from Year 1 to Form 5 (Pandai Education Sdn Bhd, 
n.d.-a). Founded in January 2020, it grew rapidly during pandemic school closures 
(EdTechReview, 2022). It follows a freemium model where a basic version is free, while 
full access requires a monthly Premium subscription (Pandai Education Sdn Bhd, n.d.-b).

Its audience is overwhelmingly young. Three-quarters of its users are primary 
students aged 7 to 12, and around a quarter live in rural areas (MIT Solve, n.d.). 
Parents and teachers are secondary users, with dedicated dashboards for monitoring 
students and setting work.

Pandai is significant in Malaysia for three reasons. First, it operates at scale, 
with the company reporting over one million users (BFM, 2025). Second, it is 
expanding into public education, partnering with the Ministry of Education to 
introduce its AI tools in schools (500 Global, 2025). Third, it has a commercial 
interest in engagement: its CEO has stated an aim to increase daily usage from 
57 to 90 minutes (EdTechReview, 2022). Given its large child user base and its 
interest in their time, Pandai deserves a careful ethical review.

In Part 1, we identified four issues, which are children's data and consent, AI chatbot 
transparency, behaviour shaping through rewards, and inconsistent privacy 
disclosures. This report extends that work with new first-hand evidence, 
evaluates each issue against the Software Engineering Code of Ethics 
(ACM/IEEE-CS, 1999), and applies Kantian deontology and utilitarianism where the 
Code falls short.

## 2. Stakeholders

Pandai affects both the people who use it and people who never open it. For each 
group, we set out the features that affect them, how, and the evidence.

### 2.1 Direct Stakeholders

Direct stakeholders use Pandai or make decisions about it.

**Students (Issues 1–4).** Students aged 6 to 18 are Pandai's primary users and 
are affected by every issue we identified. They register with only a name, 
username and password, with no parent step, and are then asked for a home 
address in exchange for gifts and rewards, although this step can be skipped 
(Figure 3.1a). They also chat with Ask Pbot, which could not explain how 
conversations are stored [Fig: pbot]. Their routines are shaped by 
gamification: coins expire within 36 hours unless a quiz is submitted, national 
leaderboards display their names and photos, and rewards include gaming 
credits [Fig: coins], [Fig: leaderboard], [Fig: vouchers]. Such mechanics risk 
shifting motivation from learning towards compulsive engagement (Radesky et al., 
2022).

**Registered parents (Issues 1, 3 and 4).** Parents link to a child using only 
a six-digit PIN, with no proof of guardianship, and can then switch into the 
child's account without the child being notified (Figures 3.1b, 3.1d). The 
coin-expiry prompt directs them towards a Premium subscription [Fig: coins]. 
They also face contradictory disclosures: Google Play states that no data is 
shared with third parties, while the App Store lists data used to track users 
across other companies' apps [Fig: labels]. This prevents an informed choice 
about their child's data (Arkalakis et al., 2024).

**Pandai Education Sdn Bhd and its developers (Issues 1–4).** The company 
benefits commercially from easy sign-up and engagement-driven retention. Its 
developers build the countdowns, locked chapters and AI features, yet business 
decisions such as linking coin retention to subscriptions rest with management. 
This places developers under the Code's duties to protect privacy and avoid 
deception (ACM/IEEE-CS, 1999, Clauses 1.03, 1.06).

**Business partners (Issues 2–4).** The Ministry of Education has worked with 
Pandai to introduce its AI tools in schools (500 Global, 2025), lending the app 
public credibility and sharing responsibility for its data practices. Reward 
partners reach young users through gaming vouchers [Fig: vouchers]. The privacy 
policy also permits sharing data with unnamed third parties for 
"personalisation" and "behavioural analysis" (Pandai Education Sdn Bhd, 2020), 
so families cannot tell which companies receive their children's data.

### 2.2 Indirect Stakeholders

Indirect stakeholders never use Pandai themselves but are still affected by how 
it is designed.

**Legal guardians who have not registered (Issue 1).** Pandai's privacy policy 
deems personal data relating to minors to be given "with the consent of the 
minor's legal guardian", and treats the child's registration as that consent 
(Pandai Education Sdn Bhd, 2020; Figure 3.1c). A guardian who has never heard of 
Pandai therefore has consent recorded on their behalf. Their child can register 
with no parent step and be asked for a home address (Figure 3.1a), so household 
data may be collected without the guardian's knowledge. Guardians also cannot 
control who gains access: any adult who obtains the child's PIN can link to the 
account and switch into it, and more than one adult can do so (Figures 3.1b, 
3.1f). Although accounts can be deleted, this is only possible from inside the 
app (Figure 3.1h), which an unregistered guardian may not know exists.

**Schools and non-using teachers (Issues 2 and 4).** As Pandai's work with the 
Ministry brings it into classrooms (500 Global, 2025), schools and teachers who 
never use the app may still be expected to recommend it. Yet Ask Pbot could not 
explain how chats are stored [Fig: pbot], and the privacy policy, unchanged 
since 2020, never mentions AI (Figure 3.1c). Schools may therefore be 
encouraging a tool whose handling of pupils' data they cannot explain to parents.

### 3.1 Issue 1: Children's Data and Consent

**Claim:** In how it obtains consent for children's data and controls access to 
children's accounts, Pandai breaks Clauses 1.03 and 3.12 of the SE Code 
(ACM/IEEE-CS, 1999), although it largely meets Clause 1.06 by offering working 
account deletion.

**Evidence:** Pandai enforces an age range of 6 to 18 at sign-up, so it knows 
every student user is a minor. Yet consent is implied by registration alone, with 
no parent step (Figure 3.1a).

<p align="left">
  <img src="evidence/3-1a-signup.png" alt="Student sign-up screens" width="750">
</p>

*Figure 3.1a. Student sign-up: (left) consent implied by registering; (middle) 
enforced age range of 6–18; (right) home address request with a Skip option.*

Parent linking is optional and requires only the child's six-digit PIN, after 
which the parent can switch into the child's account (Figure 3.1b).

<p align="left">
  <img src="evidence/3-1b-parent-link.png" alt="Parent linking by PIN" width="750">
</p>

*Figure 3.1b. Parent account: (left) a child is added using only a six-digit PIN; 
(middle) confirmation of the link; (right) dashboard with "Switch as" access to 
the child's account.*

The privacy policy deems any data relating to minors to be given "with the consent 
of the minor's legal guardian", treating the child's registration as that consent. 
It also remains dated 7 October 2020, predating the AI features added since 
(Pandai Education Sdn Bhd, 2020; Figure 3.1c).

<p align="left">
  <img src="evidence/3-1c-policy.png" alt="Pandai privacy policy" width="300">
</p>

*Figure 3.1c. Pandai's privacy policy, effective 7 October 2020.*

Our follow-up tests produced five new findings. First, when a parent linked to a 
student account, the student received no notification, and the student profile 
offers no way to see which adults are linked. The student is told only in general 
terms that parents and teachers can view their progress (Figure 3.1d).

<p align="left">
  <img src="evidence/3-1d-link-parent.png" alt="Parent enters child's PIN" width="230">
  <img src="evidence/3-1d-link-student.png" alt="Student notifications empty" width="230">
  <img src="evidence/3-1d-student-share-pin.png" alt="Student share progress screen" width="230">
</p>

*Figure 3.1d. Link test: (left) parent enters the child's PIN; (middle) the 
student's notifications remain empty after linking; (right) the student's only 
information about access is a generic "Share My Progress" notice.*

Second, only the parent can remove a link (Figure 3.1e). The child cannot, because 
they cannot see who is linked.

<p align="left">
  <img src="evidence/3-1e-unlink-parent.png" alt="Parent removes child" width="700">
</p>

*Figure 3.1e. Only the parent can remove a link: (left) "Remove Child" option; 
(middle) confirmation; (right) child removed.*

Third, a second, unrelated parent account linked to the same student using the 
same PIN, so any number of adults can connect to one child (Figure 3.1f).

<p align="left">
  <img src="evidence/3-1f-second-parent.png" alt="Second parent links to same child" width="500">
</p>

*Figure 3.1f. A second, unrelated parent account (John2 Doe) links to the same 
student using the same PIN.*

Fourth, switching into the child's account from the parent dashboard opened the 
student's own dashboard, with the same view the child sees after logging in. 
From there, the parent could open the child's Ask Pbot history, including an 
earlier chat the child had started (Figure 3.1g).

<p align="left">
  <img src="evidence/3-1g-switch-as-child.png" alt="Parent switched into child's account" width="500">
</p>

*Figure 3.1g. After "Switch as Jane": (left) the child's dashboard; (right) the 
child's Ask Pbot chat history, visible to the parent.*

Fifth, both parent and student accounts can be deleted in the app, through 
Manage Account → "Delete My Account". After deletion, the account could no longer 
sign in ("User not found"), and the deleted student no longer appeared on the 
linked parent's dashboard (Figure 3.1h). However, the confirmation message does 
not state which data is deleted, such as quiz results or Ask Pbot chats.

<p align="left">
  <img src="evidence/3-1h-delete-parent.png" alt="Parent account deletion" width="600">
</p>
<p align="left">
  <img src="evidence/3-1h-delete-child.png" alt="Student account deletion" width="400">
</p>

*Figure 3.1h. Account deletion: (top) a parent account is deleted and can no 
longer sign in; (bottom) the student account offers the same option.*


**Reasoning:** Clause 1.03 requires engineers to approve software only if it does 
not diminish privacy. Deeming a guardian to have consented through a child's 
registration means data from known minors is collected without any adult 
involvement, matching the pattern Reyes et al. (2018) found across child-directed 
apps. We therefore judge this a breach. Clause 3.12 requires software that 
respects the privacy of those it affects. Sign-up collects only a name, username 
and password, but the link tests reveal a more serious gap. Any number of adults 
holding the PIN can link to a child, switch into their account and view their 
Ask Pbot history, while the child receives no notification and cannot see or 
remove those links. This contradicts the policy's own promise to put users "in 
control" of their information (Pandai Education Sdn Bhd, 2020), so we judge 
Clause 3.12 breached. Clause 1.06 requires honesty about software, and here 
Pandai largely meets it: the policy promises that users can delete their 
information, and our test confirmed a working in-app deletion. The confirmation 
message, however, does not explain what is removed, so users cannot verify that 
the promise is fully kept.

**Counterpoint:** Pandai could argue that it minimises data at sign-up, that the 
address request can be skipped, that parental oversight protects children, and 
that its policy references Malaysia's Personal Data Protection Act 2010. 
Oversight by a genuine parent is legitimate, but the system cannot tell a parent 
from any other adult who obtains the PIN. And even if the practice is lawful, 
children understand commercial uses of their data poorly and cannot reliably 
consent for themselves (Livingstone et al., 2019). Legal compliance therefore 
does not remove the ethical responsibility the SE Code places on engineers.


### 3.3 Issue 3: Behaviour shaping

**Claim:** Pandai's coin system diverges from Clause 1.03 of the SE Code and only partly meets Clause 1.02 (ACM/IEEE-CS, 1999). Rewards depend on learning tasks and parents can hide vouchers, but loss-framed coin expiry, free-tier limits and Premium-only coin permanence tie children's engagement to subscription sales. The public leaderboard adds social pressure and exposure.

**Evidence:** We found that coins expire after 36 hours unless a quiz is submitted, and that the prompt offers a subscription to keep them (Figure 3.3a).

<p align="left">
  <img src="evidence\3-3a-coins-expiry.png" alt="Coin-expiry" width="200">
</p>

*Figure 3.3a. Coins expire after 36 hours, unless a quiz is submitted* 

These features reach a young audience, since three-quarters of Pandai's users are primary students aged 7 to 12 (MIT Solve, n.d.), and Pandai's CEO has stated an aim to raise average daily use from 57 to 90 minutes (EdTechReview, 2022). Our follow-up tests produced six new findings.

First, coins are also earned through recurring Coin Quest tasks, such as bookmarking 16 questions daily for six coins or five questions monthly for two (Figure 3.3b). Daily tasks give children a reason to open the app every day, and they reward activity such as bookmarking rather than just learning outcomes.

<p align="left">
  <img src="evidence\3-3b-coin-quest.png" alt="Coin-quest" width="200">
</p>

*Figure 3.3b: Coin Quest screen.*

Second, finishing a quiz showed +1 coin and −1 heart, and moving to the next topic costs a coin unless 12 stars are earned. "Practice New Set" is tagged Premium (Figure 3.3c). When students use one or more hearts, a heart is renewed every 30 minutes.

<p align="left">
  <img src="evidence\3-3c-quiz-result.png" alt="Quiz-result" width="200">
</p>

*Figure 3.3c: Quiz result screen*

Third, free users hit a paywall. The app tells them they are out of quizzes and that free users get only four quizzes per topic, while Premium is advertised with unlimited coins and hearts (Figure 3.3d). Premium costs RM96 per month and Premium Lite RM30 per month, as well as yearly subscription at RM1195 and yearly Premium Lite for RM360.  (Pandai Support, n.d.).

<p align="left">
  <img src="evidence\3-3d-premium-prompt.png" alt="Premium" width="200">
</p>

*Figure 3.3d: Premium prompt for quizzes*

Fourth, the parent account has an Evoucher setting that lets parents show or hide each reward. It also states that coins earned on Premium never expire (Figure 3.3e), which confirms that paying is the only way to stop coins expiring. We found no option for parents to remove their child from the leaderboard, and no break/screen time notification in about 30 minutes of use.

<p align="left">
  <img src="evidence\3-3e-evoucher-settings.png" alt="Evoucher" width="200">
</p>

*Figure 3.3e: Parent E-voucher settings*

Fifth, the eVoucher page lists gaming credit and other vouchers, tagged Premium or Premium Lite, while the e-postcard appears available to free users (Figure 3.3f). Redeeming shows a confirmation box stating that coins will be deducted and that the voucher is single-use and non-refundable. The box shows no age check or parent approval.

<p align="left">
  <img src="evidence\3-3f-voucher-redemption.png" alt="Redemption" width="450">
</p>

*Figure 3.3f: eVoucher page and Redemption confirmation.*

Sixth, Pandai ranks children on a monthly leaderboard with school, state and national tabs, showing names, photos and scores (Figure 3.3h). The child privacy setting allows the options for profile picture and name, school, year, birthday, age and location, etc. to be hidden, but by default, these fields are selected to be displayed. (Figure 3.3g). Pandai describes the profile as an online resume to be noticed by future schools and employers. 

<p align="left">
  <img src="evidence\3-3g-privacy-settings.png" alt="Privacy-settings" width="200">
</p>

*Figure 3.3g: Child privacy settings from parent account with Name and Profile picture manually unselected.*

<p align="left">
  <img src="evidence\3-3h-leaderboard.png" alt="Leaderboard" width="200">
</p>

*Figure 3.3h: Leaderboard Screen*


**Reasoning:** Clause 1.03 requires engineers to approve software only if they have a well-founded belief that it does not diminish quality of life or privacy. We cannot show that these features harm children, but the design gives reasons to doubt that belief. Coin expiry resembles the time pressure Radesky et al. (2022) found in children's apps. It frames the reward as something the child will lose, and the only permanent fix is a subscription, which fits Gray et al.'s (2018) account of design that steers users towards business goals. Daily Coin Quest tasks, streaks, a coin cost for new topics and a four-quiz cap for free users add further reasons to return every day and to pay. This matches the CEO's usage target, and the absence of break reminders and time limits means nothing in the design pushes the other way. Under Kim and Werbach's (2016) test, gamification is ethical only when it respects users' autonomy and serves their interests. Children aged 7 to 12 are less able to recognise manipulative design (Radesky et al., 2022), so their autonomy is weak from the start. The parent setting helps, but it controls only which rewards are visible, not the pressure that earns them.
The leaderboard's main problem is exposure, which engages the privacy limb of Clause 1.03. However the hide settings mitigate this. Research on leaderboards for children is mixed. Almo et al. (2024) report that leaderboards can demotivate children and may harm those prone to anxiety, while Nuijten et al. (2021) found that team-based comparison motivated preadolescents more than individual competition.
Clause 1.02 requires engineers to balance the interests of employers and users with the public good. Pandai partly meets this through task-based rewards and the parent voucher toggle. However, loss framing, the free-tier cap and the usage target tilt the balance towards commercial interests. This also falls short of the ICO's (2020) Children's Code, which expects services to act in the best interests of the child. Clause 2.07 asks engineers to report problematic features to their employer. We cannot see whether anyone at Pandai did, and decisions such as linking coin permanence to Premium are likely made by management, so we cannot judge whether this clause is met.

**Counterpoint:** Pandai could argue that a free tier needs a revenue model, that expiring coins and streaks encourage regular practice, that parents can hide rewards, and that students can hide their details. These are genuine benefits and safeguards, and a four-quiz cap is a normal freemium limit. Our evidence does not show that children are harmed. However, regular practice does not require loss framing, and the issue is that these pressures are applied to children who are less able to resist them. Nuijten et al. (2021) also found that engagement through comparison did not necessarily lead to more effort. On balance, Pandai's reward system offers real educational value, but its loss framing and subscription links leave children less protected than Clauses 1.02 and 1.03 expect.

## 6. Recommendations
Each recommendation responds to one issue from Section 3 and names the SE Code clause it would help Pandai meet (ACM/IEEE-CS, 1999). We ground each one in the two theories we applied: Kantian deontology asks whether children are treated as ends in themselves, with real consent and honest information, and utilitarianism asks whether the change reduces harm at a cost that is small by comparison.

**R1. Verify guardian consent and control access to children's accounts (Issue 1; Clauses 1.03, 3.12).**
Pandai currently treats a child's registration as their guardian's consent, and any adult with a six-digit PIN can link to a child and read their chats. We recommend a guardian confirmation step at sign-up for under-13s, before any home address is requested, and parent linking that needs approval from an existing guardian. The student profile should also show which adults are linked.

Deontological: Consent that nobody actually gave cannot justify collecting a child's data. Pandai uses the child as a means to its own ends, and the "deemed consent" rule could not be universalised without making consent meaningless.
Utilitarian: One extra sign-up step costs each family about a minute. It prevents unknown adults gaining access to children's accounts and household data being collected unnoticed, so the benefit clearly outweighs the cost.

**R2. Be honest about who can read Ask Pbot chats (Issue 2; Clauses 1.04, 1.06).**
Pbot and Pandai's support chatbot could not say who sees a child's chats, even though any linked adult can. Pbot should tell children at the start that linked adults can read their chats, and its answers about storage should match what the system does. The privacy policy should be updated to cover AI and chat data.

Deontological: A child cannot choose freely what to ask if they are misled about who is listening, and understating parental access is a form of deception.
Utilitarian: A short notice costs almost nothing and lets children and parents decide what to share, so welfare rises.

**R3. Reduce the pressure built into the rewards (Issue 3; Clauses 1.02, 1.03).**
Coin expiry, the free-tier quiz cap and daily tasks push children to return every day and families to pay. We recommend four changes: stop making Premium the only way to keep coins, add a default break reminder and time limit that parents can adjust, let parents switch off the leaderboard and approve voucher redemption, and make the leaderboard opt-in for under-13s and based on school or class teams.

Deontological: Loss framing aimed at 7 to 12 year olds, who struggle to recognise manipulative design (Radesky et al., 2022), treats their attention as something to extract. These changes let children study for their own reasons.
Utilitarian: Most of the benefit (regular practice, study habits) survives without loss framing, while anxiety, overuse and pressure to pay fall. Net welfare rises, even though Pandai's usage target would likely drop.

**R4. Give parents one consistent account of data practices (Issue 4; Clauses 1.06, 6.07).**
The Google Play label, the App Store label and the privacy policy tell parents three different things. Pandai should align them, name the third parties that receive data, explain what "behavioural analysis" involves and review all three each year.

Deontological: The duty of honesty is owed to the parent making the decision, not to each store's rules, so consistent disclosure is required even if each label is defensible alone.
Utilitarian: Parents can only weigh the risks with an accurate picture. One clear disclosure benefits over one million users at little cost.

**R5. Review ethics before features ship (all issues; Clauses 1.02, 2.07).**
Pandai should assess the impact on children's rights and data before releasing engagement or AI features, and give developers a clear way to raise concerns, so decisions like linking coins to subscriptions are not left to management alone. The Ministry of Education partnership should expand only after R1, R2 and R4 are in place, since school endorsement makes it hard for families to refuse. The ICO's (2020) Children's Code offers a ready-made benchmark.

Deontological: Responsibility for harm cannot be passed up to management, so developers need the means to act on their duties.
Utilitarian: Reviewing a feature before release is cheaper than fixing harms after they reach over one million users.
