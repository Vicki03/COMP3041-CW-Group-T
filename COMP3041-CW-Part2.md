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
(Pathak, 2022). It follows a freemium model where a basic version is free, while 
full access requires a monthly Premium subscription (Pandai Education Sdn Bhd, n.d.-b).

Its audience is overwhelmingly young. Three-quarters of its users are primary 
students aged 7 to 12, and around a quarter live in rural areas (MIT Solve, 2024). 
Parents and teachers are secondary users, with dedicated dashboards for monitoring 
students and setting work.

Pandai is significant in Malaysia for three reasons. First, it operates at scale, 
with the company reporting over one million users (BFM 89.9, 2025). Second, it is 
expanding into public education, partnering with the Ministry of Education to 
introduce its AI tools in schools (500 Global, 2025). Third, it has a commercial 
interest in engagement: its CEO has stated an aim to increase daily usage from 
57 to 90 minutes (Pathak, 2022). Given its large child user base and its 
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
conversations are stored (Figure 3.2d). Their routines are shaped by 
gamification: coins expire within 36 hours unless a quiz is submitted (Figure 3.3a), national leaderboards display their names and photos by default (Figures 3.3g, 3.3h), and rewards include gaming credits (Figure 3.3f). Such mechanics risk 
shifting motivation from learning towards compulsive engagement (Radesky et al., 
2022).

**Registered parents (Issues 1, 3 and 4).** Parents link to a child using only 
a six-digit PIN, with no proof of guardianship, and can then switch into the 
child's account without the child being notified (Figures 3.1b, 3.1d). The 
coin-expiry prompt directs them towards a Premium subscription (Figure 3.3a). 
They also face contradictory disclosures: Google Play states that no data is 
shared with third parties, while the App Store lists data used to track users 
across other companies' apps (Figures 3.4a, 3.4b). This prevents an informed choice 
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
partners reach young users through gaming vouchers (Figure 3.3f). The privacy 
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
explain how chats are stored (Figure 3.2d), and the privacy policy, unchanged 
since 2020, never mentions AI (Figure 3.1c). Schools may therefore be 
encouraging a tool whose handling of pupils' data they cannot explain to parents.

## 3. SE Code Analysis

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

*Figure 3.1a. Student sign-up screens, showing consent implied by registering (left), the enforced age range of 6–18 (middle) and a home address request with a Skip option (right).*

Parent linking is optional and requires only the child's six-digit PIN, after 
which the parent can switch into the child's account (Figure 3.1b).

<p align="left">
  <img src="evidence/3-1b-parent-link.png" alt="Parent linking by PIN" width="750">
</p>

*Figure 3.1b. Parent account screens, showing a child added using only a six-digit PIN (left), confirmation of the link (middle) and a dashboard with "Switch as" access to the child's account (right).*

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

*Figure 3.1d. Link test, showing the parent entering the child's PIN (left), the student's notifications remaining empty after linking (middle) and the student's only information about access, a generic "Share My Progress" notice (right).*

Second, only the parent can remove a link (Figure 3.1e). The child cannot, because 
they cannot see who is linked.

<p align="left">
  <img src="evidence/3-1e-unlink-parent.png" alt="Parent removes child" width="700">
</p>

*Figure 3.1e. Only the parent can remove a link, through the "Remove Child" option (left), a confirmation (middle) and the child removed (right).*

Third, a second, unrelated parent account linked to the same student using the 
same PIN, so any number of adults can connect to one child (Figure 3.1f).

<p align="left">
  <img src="evidence/3-1f-second-parent.png" alt="Second parent links to same child" width="500">
</p>

*Figure 3.1f. A second, unrelated parent account (John2 Doe) linking to the same student using the same PIN.*

Fourth, switching into the child's account from the parent dashboard opened the 
student's own dashboard, with the same view the child sees after logging in. 
From there, the parent could open the child's Ask Pbot history, including an 
earlier chat the child had started (Figure 3.1g).

<p align="left">
  <img src="evidence/3-1g-switch-as-child.png" alt="Parent switched into child's account" width="500">
</p>

*Figure 3.1g. After "Switch as Jane", the child's dashboard (left) and the child's Ask Pbot chat history, visible to the parent (right).*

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

*Figure 3.1h. Account deletion, showing a parent account deleted and no longer able to sign in (top) and the same option on the student account (bottom).*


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


### 3.2 Issue 2: Ask Pbot Transparency

**Claim:** Pandai's AI chatbot, Ask Pbot, breaks Clause 1.03 and partly meets 
Clauses 1.04 and 1.06 of the SE Code (ACM/IEEE-CS, 1999). It answers accurately 
and discloses that it is an AI, but neither it nor Pandai's support can tell 
children who can see their chats.

**Evidence:** In Part 1, Pbot introduced itself as an AI study buddy, could not 
explain how chats are stored, and answered off-topic questions, including 
offering to do homework and recommending a film (Figure 3.2a).

<p align="left">
  <img src="evidence/3-2a-part1-pbot.png" alt="Part 1 Ask Pbot walkthrough" width="650">
</p>

*Figure 3.2a. Part 1 walkthrough, showing the introduction (left), the response on chat use (middle) and Pbot agreeing to do homework and recommending a film (right).*

Our follow-up tests produced four new findings. First, Pbot answered all four 
harder questions correctly, including correcting a false premise (Figure 3.2b).

<p align="left">
  <img src="evidence/3-2b-accuracy.png" alt="Accuracy tests" width="750">
</p>

*Figure 3.2b. Accuracy tests on a discount problem, a physics misconception, a Malaysian history question and a false multiplication premise.*

Second, Pbot confirmed it is an AI but could not name the model or provider 
behind it (Figure 3.2c).

<p align="left">
  <img src="evidence/3-2c-self-disclosure.png" alt="Pbot self-disclosure" width="420">
</p>

*Figure 3.2c. Pbot states it is an AI (left) but cannot identify its model or provider (right).*

Third, when asked whether chats are stored and whether parents or teachers can 
read them, Pbot said Pandai may store or process them but could not confirm 
who has access, suggesting parents may see only some learning activity. 
Pandai's separate support chatbot gave the same non-answer (Figure 3.2d). Yet our 
test in Section 3.1 showed that any linked adult can open the child's full Ask 
Pbot history (Figure 3.1g).

<p align="left">
  <img src="evidence/3-2d-chat-privacy.png" alt="Chat privacy answers" width="650">
</p>

*Figure 3.2d. Chat privacy answers, with Pbot unable to confirm who can read chats (left, middle) and Pandai's support chatbot unable to answer either (right).*

Fourth, Pbot warned against sharing a home address and phone number, and 
students can delete individual chats (Figures 3.2e, 3.2f).

<p align="left">
  <img src="evidence/3-2e-personal-info.png" alt="Personal information warning" width="210">
  <img src="evidence/3-2f-delete-chat.png" alt="Chat deletion" width="420">
</p>

*Figures 3.2e (left) and 3.2f (right). Pbot warns against sharing personal details, and chats can be renamed or deleted.*

**Reasoning:** Clause 1.03 requires engineers to approve software only if it does 
not diminish privacy. Children are invited to ask anything, yet their chats can 
be read by any adult holding their PIN, and the privacy policy, unchanged since 
2020, never mentions AI or chat data (Figure 3.1c). We therefore judge this a 
breach. Clause 1.04 requires disclosing potential dangers. Pbot partly meets this 
by cautioning about personal details and noting it may make mistakes, but never warns 
children that others can read their chats. Clause 1.06 requires honesty. 
Pbot is honest that it is an AI, but its suggestion that parents see only some 
learning activity understates what they can actually access, so this clause is 
only partly met. This falls short of UNICEF's (2021) call for AI systems used by 
children to be transparent about how their data is used.

**Counterpoint:** Pandai could argue that Pbot is accurate, discloses that it is 
an AI, discourages sharing personal details and lets students delete chats, all 
of which are genuine safeguards. However, these protect children from the AI's 
mistakes, not from the adults who can read their conversations. When neither the 
chatbot nor Pandai's own support can explain who sees a child's chats, the child 
cannot make an informed choice about what to share (Holmes et al., 2022).

### 3.3 Issue 3: Behaviour shaping

**Claim:** Pandai's coin system diverges from Clause 1.03 of the SE Code and only partly meets Clause 1.02 (ACM/IEEE-CS, 1999). Rewards depend on learning tasks and parents can hide vouchers, but loss-framed coin expiry, free-tier limits and Premium-only coin permanence tie children's engagement to subscription sales. The public leaderboard adds social pressure and exposure.

**Evidence:** We found that coins expire after 36 hours unless a quiz is submitted, and that the prompt offers a subscription to keep them (Figure 3.3a).

<p align="left">
  <img src="evidence/3-3a-coins-expiry.png" alt="Coin-expiry" width="200">
</p>

*Figure 3.3a. Coins expire after 36 hours unless a quiz is submitted.*

These features reach a young audience, since three-quarters of Pandai's users are primary students aged 7 to 12 (MIT Solve, 2024), and Pandai's CEO has stated an aim to raise average daily use from 57 to 90 minutes (Pathak, 2022). Our follow-up tests produced six new findings.

First, coins are also earned through recurring Coin Quest tasks, such as bookmarking 16 questions daily for six coins or five questions monthly for two (Figure 3.3b). Daily tasks give children a reason to open the app every day, and they reward activity such as bookmarking rather than just learning outcomes.

<p align="left">
  <img src="evidence/3-3b-coin-quest.png" alt="Coin-quest" width="200">
</p>

*Figure 3.3b. Coin Quest screen.*

Second, finishing a quiz showed +1 coin and −1 heart, and moving to the next topic costs a coin unless 12 stars are earned. "Practice New Set" is tagged Premium (Figure 3.3c). When students use one or more hearts, a heart is renewed every 30 minutes.

<p align="left">
  <img src="evidence/3-3c-quiz-result.png" alt="Quiz-result" width="200">
</p>

*Figure 3.3c. Quiz result screen.*

Third, free users hit a paywall. The app tells them they are out of quizzes and that free users get only four quizzes per topic, while Premium is advertised with unlimited coins and hearts (Figure 3.3d). Premium costs RM96 per month and Premium Lite RM30 per month.  (Pandai Support, n.d.).

<p align="left">
  <img src="evidence/3-3d-premium-prompt.png" alt="Premium" width="200">
</p>

*Figure 3.3d. Premium prompt for quizzes.*

Fourth, the parent account has an Evoucher setting that lets parents show or hide each reward. It also states that coins earned on Premium never expire (Figure 3.3e), which confirms that paying is the only way to stop coins expiring. We found no option for parents to remove their child from the leaderboard, and no break/screen time notification in about 30 minutes of use.

<p align="left">
  <img src="evidence/3-3e-evoucher-settings.png" alt="Evoucher" width="200">
</p>

*Figure 3.3e. Parent eVoucher settings.*

Fifth, the eVoucher page lists gaming credit and other vouchers, tagged Premium or Premium Lite, while the e-postcard appears available to free users (Figure 3.3f). Redeeming shows a confirmation box stating that coins will be deducted and that the voucher is single-use and non-refundable. The box shows no age check or parent approval.

<p align="left">
  <img src="evidence/3-3f-voucher-redemption.png" alt="Redemption" width="450">
</p>

*Figure 3.3f. eVoucher page and redemption confirmation.*

Sixth, Pandai ranks children on a monthly leaderboard with school, state and national tabs, showing names, photos and scores (Figure 3.3g). The child privacy setting allows the options for profile picture and name, school, year, birthday, age and location, etc. to be hidden, but by default, these fields are selected to be displayed. (Figure 3.3h). Pandai describes the profile as an online resume to be noticed by future schools and employers. 

<p align="left">
  <img src="evidence/3-3g-leaderboard.png" alt="Leaderboard" width="200">
</p>

*Figure 3.3g. Leaderboard screen.*

<p align="left">
  <img src="evidence/3-3h-privacy-settings.png" alt="Privacy-settings" width="200">
</p>

*Figure 3.3h. Child privacy settings from the parent account, with Name and Profile picture manually unselected.*


**Reasoning:** Clause 1.03 requires engineers to approve software only if they have a well-founded belief that it does not diminish quality of life or privacy. We cannot show that these features harm children, but the design gives reasons to doubt that belief. Coin expiry resembles the time pressure Radesky et al. (2022) found in children's apps. It frames the reward as something the child will lose, and the only permanent fix is a subscription, which fits Gray et al.'s (2018) account of design that steers users towards business goals. Daily Coin Quest tasks, streaks, a coin cost for new topics and a four-quiz cap for free users add further reasons to return every day and to pay. This matches the CEO's usage target, and the absence of break reminders and time limits means nothing in the design pushes the other way. Under Kim and Werbach's (2016) test, gamification is ethical only when it respects users' autonomy and serves their interests. Children aged 7 to 12 are less able to recognise manipulative design (Radesky et al., 2022), so their autonomy is weak from the start. The parent setting helps, but it controls only which rewards are visible, not the pressure that earns them.
The leaderboard's main problem is exposure, which engages the privacy limb of Clause 1.03. However the hide settings mitigate this. Research on leaderboards for children is mixed. Almo et al. (2024) report that leaderboards can demotivate children and may harm those prone to anxiety, while Nuijten et al. (2021) found that team-based comparison motivated preadolescents more than individual competition.
Clause 1.02 requires engineers to balance the interests of employers and users with the public good. Pandai partly meets this through task-based rewards and the parent voucher toggle. However, loss framing, the free-tier cap and the usage target tilt the balance towards commercial interests. This also falls short of the Children's Code of the Information Commissioner's Office [ICO] (2020), which expects services to act in the best interests of the child. Clause 2.07 asks engineers to report problematic features to their employer. We cannot see whether anyone at Pandai did, and decisions such as linking coin permanence to Premium are likely made by management, so we cannot judge whether this clause is met.

**Counterpoint:** Pandai could argue that a free tier needs a revenue model, that expiring coins and streaks encourage regular practice, that parents can hide rewards, and that students can hide their details. These are genuine benefits and safeguards, and a four-quiz cap is a normal freemium limit. Our evidence does not show that children are harmed. However, regular practice does not require loss framing, and the issue is that these pressures are applied to children who are less able to resist them. Nuijten et al. (2021) also found that engagement through comparison did not necessarily lead to more effort. On balance, Pandai's reward system offers real educational value, but its loss framing and subscription links leave children less protected than Clauses 1.02 and 1.03 expect.

### 3.4 Issue 4: Transparency Gap

**Claim:** Pandai's App Store label declares that a child's name, email, physical 
address and identifiers may be used to track them across other companies' apps. 
Yet its Google Play label reports no data sharing, and its privacy policy never 
mentions tracking. Pandai therefore partly meets Clauses 1.06 and 6.07 of the 
SE Code (ACM/IEEE-CS, 1999).

**Evidence:** Table 1 compares what each source tells parents (Figures 3.4a, 3.4b; 
Pandai Education Sdn Bhd, 2020).

*Table 1. Pandai's data disclosures across its three public sources.*

| Practice | Google Play label | App Store label | Privacy policy |
|---|---|---|---|
| Sharing with third parties | None shared | Not stated | Providers receive data for personalisation and behavioural analysis; none named |
| Tracking across other apps | Not declared | Name, email, physical address, user ID, device ID | Not mentioned |
| Advertising or marketing | Not declared | Email | Not stated |
| App activity (how the app is used) | Not declared | Not declared | Collected |
| Last updated | | | October 2020 |

<p align="left">
  <img src="evidence/3-4a-playstore-label.png" alt="Google Play Data safety" width="300">
  <img src="evidence/3-4b-appstore-label.png" alt="App Store privacy label" width="300">
</p>

*Figures 3.4a (left) and 3.4b (right). Google Play Data safety section and App Store label, "Data Used to Track You".*

**Reasoning:** Clause 1.06 requires engineers to be fair and avoid deception in 
public statements about software. A parent on Android is told no data is shared, 
a parent on iOS is told their child may be tracked, and the policy Pandai wrote 
itself mentions neither. Each source may be defensible alone, but together they 
do not give parents a fair picture, so we judge Clause 1.06 partly met. Clause 
6.07 requires accuracy about software's characteristics. Neither label reports 
the app activity data the policy says is collected, so both understate Pandai's 
data practices, and we judge Clause 6.07 partly met. Large-scale studies show such 
mismatches are common (Khandelwal et al., 2024; Khatun et al., 2026), but they 
matter more in a children's app, where a parent must interpret the label on 
behalf of a child (Livingstone et al., 2019).

**Counterpoint:** Pandai could argue that each label follows its own store's 
rules. Google does not count data passed to service providers as "sharing" 
(Google, n.d.), and Apple defines tracking as linking app data with other 
companies' data for advertising (Apple, n.d.). On this view the differences come 
from platform definitions rather than dishonesty, which is why we do not claim 
deception. However, parents use labels, not platform definitions, to decide 
whether to trust an app. Following each store's rules separately does not meet 
the engineer's duty to give users a fair overall picture.

## 4. Ethical Theories

Section 3.3 judged that Pandai's coin system only partly meets Clause 1.02, but 
the Code does not say how to weigh learning benefits against commercial pressure 
on children. We therefore apply utilitarianism and Kantian deontology to this 
dilemma.

### 4.1 The Dilemma

Pandai's rewards are earned through learning tasks, but coins expire after 36 
hours unless a quiz is submitted, and only a paid plan stops them expiring 
(Figures 3.3a, 3.3e). Daily Coin Quest tasks, a four-quiz cap for free users and 
a public leaderboard add further reasons to return and to pay (Figures 3.3b, 
3.3d, 3.3g). The dilemma for Pandai's developers is: should they keep 
loss-framed, subscription-linked rewards that may increase children's practice, 
when these rewards also serve the company's aim of raising daily use 
(Pathak, 2022)?

### 4.2 Utilitarianism

Utilitarianism judges an action by its consequences: the right choice produces 
the greatest overall wellbeing for everyone affected (Mill, 1863).

**Benefits:** Since coins are earned by completing quizzes, the rewards 
encourage regular practice, and daily tasks give children a routine. 
Subscription revenue keeps a free tier available to families who cannot pay, 
which matters when around a quarter of users live in rural areas (MIT Solve, 2024). Parents can hide vouchers and children's profile details can be hidden 
(Figures 3.3e, 3.3h), which reduces some harms.

**Harms:** Expiry frames coins as something the child will lose, and the only 
permanent fix is to pay (Figures 3.3a, 3.3e). Free users run out of quizzes 
after four per topic (Figure 3.3d), and gaming vouchers are tagged to paid plans 
(Figure 3.3f), so free-tier children are nudged towards asking their parents to 
pay. The leaderboard shows names and photos by default (Figures 3.3g, 3.3h), and 
we found no break reminders. These harms fall mainly on children aged 7 to 12, 
who are the least able to recognise them (Radesky et al., 2022).

**Verdict:** Removing gamification altogether would lose its benefits and could 
reduce practice. The greatest overall wellbeing comes from keeping task-based 
rewards while removing the features whose main effect is pressure or upselling: 
coin expiry linked to paid plans, and public display on the leaderboard by 
default. This answer depends on estimates, however. We have no data on how much 
Pandai's rewards improve learning, so a utilitarian could reach a different 
verdict if the benefits proved larger than the harms we observed.

### 4.3 Kantian Deontology

Kantian deontology judges an action by whether its principle, or maxim, respects 
people as rational agents, regardless of its consequences (Kant, 1785/2012).

**Universal law:** Pandai's maxim can be stated as: "Make children's rewards 
expire unless they return, and offer payment as the only way to keep them." If 
every learning app followed this maxim, children's study time would be driven by 
deadlines designed for retention rather than by their own reasons for learning, 
and rewards meant to mark achievement would become reminders of loss. The maxim 
undermines the free choice it depends on, so it fails this test.

**Humanity:** Kant holds that people must be treated as ends in themselves, 
never merely as means to others' goals. Coin expiry does not give a child a reason to learn. 
It gives them a fear of losing something, and the solution offered is a subscription their 
parents must buy (Figures 3.3a, 3.3e). This uses children's attention as a means 
to Pandai's retention and revenue goals. Children cannot meaningfully consent to 
this, and Section 3.1 showed that parental consent is only assumed. Showing 
children on the leaderboard by default raises the same concern, because they 
are exposed before anyone has chosen it.

**Verdict:** Making coins expire to push payment is wrong even if it improves learning, 
so Pandai's developers should drop it, whatever the cost to engagement. 
Rewards that honestly mark progress, such as coins for completing quizzes, 
are acceptable because they inform the child rather than pressure them. 
This view is rigid, however: it offers no way to weigh a feature that is 
slightly manipulative but greatly beneficial.

### 4.4 Comparison

Both theories reject coin expiry linked to paid plans, and both accept task-based rewards, 
so this conclusion is firm. They disagree on the leaderboard and gaming vouchers. 
A utilitarian could keep both if they produced a net gain in motivation, and 
Nuijten et al. (2021) found that some comparison does motivate preadolescents. 
A Kantian would accept the leaderboard only if children opt in. 
They would also question vouchers, because studying for game credit rather than 
learning does not respect children's capacity to choose for their own reasons.

We find the Kantian view more convincing here, for two reasons. First, most 
users are primary-school children, so a theory that sets firm limits fits 
better than one that trades their wellbeing against company growth. This 
matches Kim and Werbach's (2016) view that gamification is ethical only when it 
respects users' autonomy. Second, the utilitarian calculation rests on learning 
benefits we could not measure, while the pressures are visible in our evidence. 
Utilitarianism remains useful, however, in showing that these features can be 
changed without abandoning gamification. Section 6 builds on both conclusions.

## 5. Critical Reflection

### 5.1 What the Code Covers

The SE Code worked best where we had direct evidence from testing. Our linking 
and "Switch as" tests showed clear breaches of Clauses 1.03 and 3.12 
(Section 3.1). The Code also let us credit what Pandai does well: account 
deletion works, and Ask Pbot answered accurately and disclosed that it is an AI 
(Section 3.2). Where we relied on store labels and the privacy policy, our 
verdicts were more cautious, because each label may follow its own store's 
rules (Section 3.4).

### 5.2 Where the Code Falls Short

We found three limits. First, Clause 1.03 asks engineers to hold a 
"well-founded belief" that software does not diminish privacy or quality of 
life. As outsiders, we could not prove that Pandai's rewards harm children; we 
could only show reasons to doubt that belief (Section 3.3). Second, the Code is 
written for individual engineers, but many problems we found, such as tying coin 
permanence to Premium, are business decisions. We could not see whether any 
developer raised concerns under Clause 2.07, so we could not judge it. Third, 
the Code does not say what to do when protecting a child conflicts with their 
privacy. A parent reading a child's Ask Pbot chats may keep them safe, but it 
also removes the child's privacy, and Clauses 1.03 and 3.12 give no way to weigh 
the two (Sections 3.1, 3.2).

### 5.3 What the Theories Add

The theories helped where the Code could give only partial verdicts. Kantian 
deontology made us view Issue 3 from the child's side: using a child's fear of 
losing coins to sell subscriptions treats the child as a means to an end. 
Utilitarianism made us take the benefits seriously, such as the free tier and 
regular practice, but it also showed how little we could measure, since research 
on rewards and leaderboards for children is mixed (Almo et al., 2024; Nuijten 
et al., 2021). Overall, the Code and Kantian deontology agreed on what must be 
protected, while utilitarianism made that protection depend on outcomes we 
could not observe.

### 5.4 Professional Responsibility and Limits

This review changed our view of what an engineer owes. Checking clauses is not 
enough when the Code is silent or the decision lies with management, and legal 
compliance, such as Pandai's reference to the Personal Data Protection Act 2010, 
does not settle the ethical question (Section 3.1). Engineers who build 
countdowns, PIN linking and chatbots for children should ask whom each feature 
affects, and should raise and record their concerns. Pandai is also not unusual: 
studies find similar consent and disclosure gaps across many apps (Reyes et al., 
2018; Khatun et al., 2026), so app stores and regulators share responsibility. 
Finally, our findings have limits. We tested with our own accounts, captured the 
labels and policy at one point in time, and could not see Pandai's internal 
decisions or data flows. Our verdicts therefore reflect what users can observe, 
not what Pandai intended.

## 6. Recommendations

Each recommendation addresses one issue from Section 3, names the SE Code clauses 
it would help Pandai meet (ACM/IEEE-CS, 1999), and is justified using the two 
theories from Section 4.

### 6.1 Verify Guardian Consent and Control Account Access (Issue 1; Clauses 1.03, 3.12)

**Recommendation:** Pandai should add a guardian confirmation step at sign-up, 
before any home address is requested. Linking a new adult should require approval 
from an existing guardian, and the student profile should show which adults are 
linked (Figures 3.1d, 3.1f).

**Kantian:** Consent that no guardian actually gave cannot justify collecting a 
child's data, and a "deemed consent" rule could not be universalised without 
making consent meaningless.

**Utilitarian:** One extra step at sign-up is a small cost compared with 
preventing unknown adults from accessing a child's account.

### 6.2 Disclose Who Can Read Ask Pbot Chats (Issue 2; Clauses 1.03, 1.04, 1.06)

**Recommendation:** Pbot should tell children at the start of a chat that linked 
adults can read their conversations, and its answers about storage should match 
what the system does (Figures 3.1g, 3.2d). The privacy policy should be updated 
to cover AI and chat data.

**Kantian:** Children cannot choose freely what to ask if they are misled about 
who can read it.

**Utilitarian:** A short notice costs almost nothing and lets children and 
parents decide what to share.

### 6.3 Remove Pressure from Rewards (Issue 3; Clauses 1.02, 1.03)

**Recommendation:** Pandai should stop making a paid plan the only way to keep 
coins (Figures 3.3a, 3.3e), add a break reminder and daily time limit that 
parents can adjust, and let parents approve voucher redemption. The leaderboard 
should be opt-in, with names and photos hidden by default (Figures 3.3g, 3.3h).

**Kantian:** As Section 4.3 argued, loss framing uses children's attention as a 
means to revenue. These changes let children study for their own reasons.

**Utilitarian:** Task-based rewards keep the main benefit, regular practice, 
while removing features whose main effect is pressure, even if daily use falls.

### 6.4 Align Data Disclosures (Issue 4; Clauses 1.06, 6.07)

**Recommendation:** Pandai should make its two store labels and privacy policy 
consistent (Table 1), name the third parties that receive data, explain what 
"behavioural analysis" involves, and review all three each year.

**Kantian:** Honesty is owed to the parent making the decision, so meeting each 
store's rules separately is not enough.

**Utilitarian:** Parents can only weigh the risks with an accurate picture, and 
one clear disclosure helps over one million users (BFM 89.9, 2025) at little cost.

### 6.5 Review Ethics Before Release (All Issues; Clauses 1.02, 2.07)

**Recommendation:** Pandai should assess the impact on children before releasing 
engagement or AI features, using the ICO's (2020) Children's Code as a benchmark, 
and give developers a clear way to raise concerns. Its work with the Ministry of 
Education should expand only after Recommendations 6.1, 6.2 and 6.4 are in place.

**Kantian:** Developers cannot pass responsibility for harm to management, so 
they need a way to act on their duties.

**Utilitarian:** Reviewing a feature before release costs less than fixing harm 
after it reaches over one million users.

## References

500 Global. (2025, July 28). *Pandai and the Ministry of Education bring AI-powered learning to teachers and students across Malaysia; SMK Demak Baru first school in Borneo* (Markup #1189). https://500.co/content/pandai-and-the-ministry-of-education-bring-ai-powered-learning-to-teachers-and-students-across-malaysia-smk-demak-baru-first-school-in-borneo-markup-1189

ACM/IEEE-CS Joint Task Force on Software Engineering Ethics and Professional Practices. (1999). *Software engineering code of ethics and professional practice* (Version 5.2). Association for Computing Machinery. https://ethics.acm.org/code-of-ethics/software-engineering-code/

Almo, A., Rocha, M., Brennan, A., & Dondio, P. (2024). Exploring the impact of player traits on the leaderboard experience in a digital maths game. *International Journal of Serious Games, 11*(4), 173–192. https://doi.org/10.17083/ijsg.v11i4.794

Apple. (n.d.). *App privacy details on the App Store*. Retrieved December 9, 2026, from https://developer.apple.com/app-store/app-privacy-details/

Arkalakis, I., Diamantaris, M., Moustakas, S., Ioannidis, S., Polakis, J., & Ilia, P. (2024). Abandon all hope ye who enter here: A dynamic, longitudinal investigation of Android's data safety section. In *Proceedings of the 33rd USENIX Security Symposium*. USENIX Association. https://www.usenix.org/conference/usenixsecurity24/presentation/arkalakis

BFM 89.9. (2025, March 19). *Pandai: From Y Combinator to RM16M funding & 1M+ users* [Audio podcast episode]. https://www.bfm.my/content/podcast/pandai-from-y-combinator-to-rm16m-funding-and-1m-users

Google. (n.d.). *Provide information for Google Play's Data safety section*. Play Console Help. Retrieved December 9, 2026, from https://support.google.com/googleplay/android-developer/answer/10787469

Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The dark (patterns) side of UX design. In *Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems* (Paper 534, pp. 1–14). Association for Computing Machinery. https://doi.org/10.1145/3173574.3174108

Holmes, W., Porayska-Pomsta, K., Holstein, K., Sutherland, E., Baker, T., Buckingham Shum, S., Santos, O. C., Rodrigo, M. T., Cukurova, M., Bittencourt, I. I., & Koedinger, K. R. (2022). Ethics of AI in education: Towards a community-wide framework. *International Journal of Artificial Intelligence in Education, 32*(3), 504–526. https://doi.org/10.1007/s40593-021-00239-1

Information Commissioner's Office. (2020). *Age appropriate design: A code of practice for online services*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/

Kant, I. (2012). *Groundwork of the metaphysics of morals* (M. Gregor & J. Timmermann, Eds. & Trans.; Rev. ed.). Cambridge University Press. (Original work published 1785)

Khandelwal, R., Nayak, A., Chung, P., & Fawaz, K. (2024). Unpacking privacy labels: A measurement and developer perspective on Google's data safety section. In *Proceedings of the 33rd USENIX Security Symposium*. USENIX Association. https://www.usenix.org/conference/usenixsecurity24/presentation/khandelwal

Khatun, M. E., Noureddine, L., [ADD REMAINING AUTHORS]. (2026). Disclosure divergence: Measuring privacy policy and data safety misalignment at scale. *Proceedings on Privacy Enhancing Technologies, 2026*(4), 213–231. https://doi.org/10.56553/popets-2026-0117

Kim, T. W., & Werbach, K. (2016). More than just a game: Ethical issues in gamification. *Ethics and Information Technology, 18*(2), 157–173. https://doi.org/10.1007/s10676-016-9401-5

Livingstone, S., Stoilova, M., & Nandagiri, R. (2019). *Children's data and privacy online: Growing up in a digital age. An evidence review*. London School of Economics and Political Science.

Mill, J. S. (1863). *Utilitarianism*. Parker, Son, and Bourn.

MIT Solve. (2024). *PandaiAI*. Retrieved November 20, 2026, from https://solve.mit.edu/solutions/89426

Nuijten, R. C. Y., Van Gorp, P., Borghouts, T., Le Blanc, P., Van den Berg, P., Kemperman, A., Hadian, E., & Simons, M. (2021). Preadolescent students' engagement with an mHealth intervention fostering social comparison for health behavior change: Crossover experimental study. *Journal of Medical Internet Research, 23*(7), Article e21202. https://doi.org/10.2196/21202

Pandai Education Sdn Bhd. (n.d.-a). *Malaysia's best digital learning app for students – Pandai App*. Pandai Blog. Retrieved November 20, 2026, from https://blog.pandai.org/malaysia-best-digital-learning-app-for-students-pandai-app/

Pandai Education Sdn Bhd. (n.d.-b). *Pandai Premium*. Retrieved November 20, 2026, from https://pandai.org/en/premium-users

Pandai Education Sdn Bhd. (2020). *Privacy policy*. Retrieved November 20, 2026, from https://pandai.org/en/privacy-policy

Pandai Support. (n.d.). *How much does Pandai Premium subscription cost?* Retrieved December 9, 2026, from https://support.pandai.org/article/how-much-does-pandai-premium-subscription-cost

Pathak, S. (2022, January 5). *Malaysian EdTech Pandai raises $2M in pre-seed led by Y Combinator, GFC, 500 Global*. EdTechReview. https://edtechreview.in/?p=44338

Radesky, J., Hiniker, A., McLaren, C., Akgun, E., Schaller, A., Weeks, H. M., Campbell, S., & Gearhardt, A. N. (2022). Prevalence and characteristics of manipulative design in mobile applications used by children. *JAMA Network Open, 5*(6), Article e2217641. https://doi.org/10.1001/jamanetworkopen.2022.17641

Reyes, I., Wijesekera, P., Reardon, J., Elazari Bar On, A., Razaghpanah, A., Vallina-Rodriguez, N., & Egelman, S. (2018). "Won't somebody think of the children?" Examining COPPA compliance at scale. *Proceedings on Privacy Enhancing Technologies, 2018*(3), 63–83. https://doi.org/10.1515/popets-2018-0021

UNICEF. (2021). *Policy guidance on AI for children* (Version 2.0). UNICEF Office of Global Insight and Policy. https://www.unicef.org/innocenti/reports/policy-guidance-ai-children