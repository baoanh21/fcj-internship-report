---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”

### Event Objectives

- Share firsthand lessons from over two decades of building internet-scale distributed systems at Amazon and AWS
- Clarify the evolving role and essential qualities of software engineers in the AI era (*Renaissance Developer*)
- Provide practical guidance on applying AI to rapid prototyping, product discovery (*Working Backwards*), and risk-aware engineering
- Inspire the Vietnamese cloud builder and student community to prioritize customer problems and engineering ownership

### Speakers

- **Dr. Werner Vogels** – Vice President & Chief Technology Officer (CTO), Amazon.com
- **AWS Community Host** – AWS Hero / Community Builder, AWS Study Group Vietnam

### Key Highlights

#### Building Internet-Scale Infrastructure and the Birth of DynamoDB

- **Outgrowing commercial software:** Over 22 years ago, Amazon's rapid growth exposed severe scalability bottlenecks in commercial relational databases during peak shopping seasons
- **Data-driven architectural redesign:** Internal workload analysis revealed that 70% of database operations were simple key-value lookups (such as shopping carts), 20% were single-table queries without joins, and only 10% required relational schemas—directly inspiring **Amazon Dynamo** and later **Amazon DynamoDB**
- **Purpose-built internal services:** At massive scale, Amazon had to build custom messaging systems, CI/CD pipelines, and shared infrastructure services from the ground up

#### Operational Resilience and Tail Latency (`p99.9` & Game Days)

- **Measuring the `99.9th` percentile (`p99.9`):** Optimizing for median latency hides poor user experiences; focusing on `p99.9` latency forces teams to eliminate tail-end bottlenecks
- **Eliminating single points of failure:** Operating across at least three independent data centers (now Availability Zones) so the platform remains functional even if one or two facilities go offline
- **Institutionalizing Game Days:** Intentionally cutting network connectivity to an entire data center to verify automated database failover without manual intervention—and building reconciliation workflows for when the failed facility comes back online

#### Customer-Centric Cloud Economics (Pay-as-You-Go)

- **Flipping traditional IT contracts:** Moving away from rigid 5-to-10-year upfront vendor licenses and audits toward a customer-controlled **pay-as-you-go** model
- **Democratizing internet scale:** Launching **Amazon S3** (*storage for the internet*) and **Amazon EC2** so startups and builders can scale globally without heavy upfront capital expenditure

#### The Five Qualities of a “Renaissance Developer” in the AI Era

- **Curious (Lifelong Learner):** Programming languages and IDEs continuously evolve (from assembly and Java to Rust; from traditional editors to AI-assisted environments); engineers must commit to lifelong learning
- **Systems Thinker:** Looking beyond isolated modules or single microservices to understand end-to-end dependencies across the entire architecture
- **Communicative:** Highlighted as the most undervalued engineering skill—uncovering the true business problem behind vague "we need AI" requests and clearly explaining trade-offs (such as the infrastructure cost difference between `99.99%` and `99.9%` availability)
- **Owner:** AI is just another tool in the developer's toolbox; engineers remain fully accountable for code correctness, security vulnerabilities, and production incidents, guided by Amazon's **Disagree and Commit** leadership principle
- **Polymath:** Developing T-shaped expertise—combining deep mastery in one technical domain with broad awareness across UI, databases, and business goals within nimble *two-pizza teams* (10–12 people)

#### AI-Accelerated Prototyping and the Working Backwards Process

- **Compressing prototype timelines:** Modern AI tools shrink prototype development from weeks to days, allowing builders to test working mockups alongside Amazon's **Working Backwards** documents (**Press Release**, **10–15 FAQs**, and **User Manual** excerpts)
- **Choosing the right tool for the problem:** Generative AI is not a silver bullet for every task—purpose-built services like **Amazon Rekognition** or traditional ML models can be faster, cheaper, and more reliable than large foundation models for targeted use cases

#### Risk-Based Code Review and Formal Verification for AI Systems

- **Calibrating review effort by risk:** Because natural-language prompts are imprecise, engineers must allocate review rigor proportionally—from quick checks on low-risk internal summaries to strict audits where PII, healthcare, or financial transactions are involved
- **Guardrails via formal verification:** Leveraging automated reasoning and formal verification under the hood to mathematically prove that autonomous AI agents stay within safe operational boundaries

### Key Takeaways

#### Design & Engineering Mindset

- **Customer-first problem solving:** Always start with the underlying customer or business problem rather than chasing the latest AI buzzword
- **Engineering ownership & pride:** Great infrastructure work is often invisible to end users, requiring strong internal craftsmanship and full accountability for AI-assisted code
- **Clear cross-functional communication:** Translating technical trade-offs (latency, availability, cost) into clear business choices is essential for every developer

#### Technical Architecture & Resilience

- **Design for failure (`Everything fails, all the time`):** Automate failover, monitor tail latency (`p99.9`), and test recovery paths before real outages occur
- **Right tool for the workload:** Match storage and database engines (key-value vs. relational) and compute tiers to actual access patterns rather than defaulting to monolithic setups

#### AI Adoption & Modernization Strategy

- **Prototype fast, validate thoroughly:** Use AI to accelerate early experimentation while preserving structured product validation (**PR/FAQ**) and risk-tiered code reviews
- **T-shaped collaboration:** Combine deep specialization with cross-domain fluency to keep small engineering teams agile and aligned

### Applying to Work

- **Apply cost-conscious, right-sized architecture to ProShop v2:** Decouple static media storage to **Amazon S3**, handle transactional emails asynchronously via **Amazon SES**, and keep EC2/VPC footprints lean under the *pay-as-you-go* model
- **Practice risk-aware AI code verification:** Thoroughly audit AI-generated backend APIs, IAM policies, and security group rules before deployment rather than trusting outputs blindly
- **Strengthen system-level documentation & communication:** Translate technical architecture diagrams and deployment workflows into clear business and operational documentation for teammates and stakeholders
- **Adopt iterative prototyping:** Build quick functional proofs of concept early to validate edge cases (such as SES sandbox limits and SSM Session Manager access) before finalizing production configurations

### Event Experience

Attending the **“Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam”** was an inspiring and eye-opening experience that connected foundational distributed systems principles with modern AI-assisted software engineering. Key highlights from my experience included:

#### Learning from industry leadership

- Hearing **Dr. Werner Vogels** recount real engineering challenges from Amazon's early days—including the origin of **DynamoDB** and **Game Days**—made abstract cloud concepts tangible and memorable.
- His perspective on why customer-obsessed *pay-as-you-go* pricing transformed the software industry reinforced the importance of designing cost-efficient architectures from day one.

#### Deepening architectural and operational thinking

- Understanding why `p99.9` tail latency matters far more than averages changed how I evaluate application performance and user experience.
- Learning how multi-AZ redundancy and automated failover work in practice clarified how resilience is engineered into cloud-native systems.

#### Leveraging modern AI tools responsibly

- The discussion on AI prototyping versus production risk helped clarify when to move fast with AI code generation and when to apply strict manual review and guardrails.
- Seeing how purpose-built AWS AI services complement generative AI reinforced a pragmatic, problem-first approach to tool selection.

#### Strengthening communication and collaboration

- Dr. Vogels's emphasis on communication as the most underrated developer skill resonated strongly with my experience collaborating across backend, infrastructure, and business analysis tasks in our team project.
- The *two-pizza team* and *Disagree and Commit* concepts offered practical frameworks for resolving technical debates constructively.

#### Lessons learned

- **Tools change, fundamentals endure:** Frameworks and AI assistants evolve rapidly, but curiosity, systems thinking, and ownership remain the core differentiators of a strong engineer.
- **Accountability cannot be delegated to AI:** Engineers own every line of code shipped to production, regardless of how it was generated.
- **Communicate in outcomes, not jargon:** Explaining technical trade-offs in terms of cost, reliability, and customer impact bridges the gap between engineering and business teams.

#### Some event photos

- *Event Recording:* [Fireside Chat with Dr. Werner: Navigating the Future of Cloud & AI in Vietnam — AWS Study Group (YouTube)](https://www.youtube.com/watch?v=jWjOIfMA9qc)

![Fireside Chat with Dr. Werner Vogels - Event Check-in](/images/4-EventParticipated/event1-checkin.jpg)

> Overall, the event not only deepened my appreciation for AWS's architectural principles and customer-centric culture, but also gave me a clear roadmap for growing into a well-rounded, communicative, and accountable engineer in the AI era.