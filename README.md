<div align="center">

<img alt="AWS Certified AI Business Strategist badge" src="docs/logo-readme.png" width="200">

# AIB-C01 Practice

Free practice questions and a timed mock exam for the **AWS Certified AI Business Strategist (AIB-C01)** exam.<br>
340 original scenario questions, 85 for each domain, a rationale for every option, no signup, no ads.

**[Start practicing](https://zghanw.github.io/aws-ai-business-strategist/)** · [Report a wrong answer](https://github.com/zghanw/aws-ai-business-strategist/issues/new/choose) · [Contribute a question](CONTRIBUTING.md)

<a href="https://zghanw.github.io/aws-ai-business-strategist/"><img alt="Live site" src="https://img.shields.io/website?url=https%3A%2F%2Fzghanw.github.io%2Faws-ai-business-strategist%2F&label=live%20site&up_message=online&down_message=offline"></a>
<a href="https://github.com/zghanw/aws-ai-business-strategist/actions/workflows/check.yml"><img alt="Question bank check" src="https://github.com/zghanw/aws-ai-business-strategist/actions/workflows/check.yml/badge.svg"></a>
<a href="https://github.com/zghanw/aws-ai-business-strategist/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/zghanw/aws-ai-business-strategist"></a>
<a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/github/license/zghanw/aws-ai-business-strategist"></a>

<br><br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/question-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/question-light.png">
  <img alt="A scenario question with the explanation shown after answering" src="docs/screenshots/question-light.png" width="760">
</picture>

</div>

## Why this exists

The AIB-C01 beta opened on 29 September 2026, and AWS's official practice exam isn't available while the exam is in beta. The free official question set has 20 questions. This site adds 340 more in the same scenario style: business judgment calls, not service trivia.

## What's inside

| Domain | Exam weight | Questions |
|---|---:|---:|
| 1. AI Fundamentals and Literacy | 24% | 85 |
| 2. AI Strategy and Business Value Creation | 28% | 85 |
| 3. AI Governance and Responsible AI Leadership | 24% | 85 |
| 4. Business Readiness, Leadership, and AI Transformation | 24% | 85 |

- Practice one domain at a time. After each answer, every option shows why it's right or wrong.
- Take a mock exam in the beta format: 85 questions in 170 minutes, split by the official domain weights.
- Get both multiple-choice and multiple-response questions, like the real exam.
- Review each result with your answer and the correct answer labeled.
- Come back to the questions you missed. They're saved in your browser.
- Use it on a phone or a laptop, in light or dark mode.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/mock-dark.png">
    <img alt="Mock exam with a timer and a question navigator" src="docs/screenshots/mock-light.png" width="370">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/results-dark.png">
    <img alt="Results page with a score for each domain" src="docs/screenshots/results-light.png" width="370">
  </picture>
</p>

## How the questions are written

Every question is original and written against the public [AIB-C01 exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html). None come from the real exam, paid courses, or dumps. They follow the style of AWS's official practice questions: a short scenario, a clear requirement, and options of similar length where every wrong answer is a plausible practice that fails one requirement. The right answer is not the longest option, and `check.js` enforces that on every change.

The questions were drafted with AI help, then checked one by one against the exam guide and AWS documentation.

Question bank last reviewed: 30 September 2026.

Think a question is wrong? [Open an issue](https://github.com/zghanw/aws-ai-business-strategist/issues/new/choose) with the question ID shown above each question. You don't need to write any code.

## Official resources

- [AIB-C01 Exam Guide](https://docs.aws.amazon.com/aws-certification/latest/ai-business-strategist-01/ai-business-strategist-01.html)
- [AWS AI Business Strategist](https://aws.amazon.com/certification/certified-ai-business-strategist/)
- [Exam Prep Plan: AWS Certified AI Business Strategist (AIB-C01)](https://skillbuilder.aws/learning-plan/B8J6KKJ45C/exam-prep-plan--aws-certified-ai-business-strategist-aibc01--english/KQ8WMK8CTE) on AWS Skill Builder

## Run it locally

It's a static site with no build step and no dependencies.

```sh
git clone https://github.com/zghanw/aws-ai-business-strategist.git
cd aws-ai-business-strategist
python -m http.server 8000
```

Then open http://localhost:8000. Run `node check.js` to validate the question bank. CI runs the same check on every push.

## Contributing

Questions live in `data/d1.js` to `data/d4.js`, one file per domain, and exam details such as the domain weights live in `exam.js`. [CONTRIBUTING.md](CONTRIBUTING.md) covers the format and the ground rules. To suggest a question or report a wrong one, use the [issue forms](https://github.com/zghanw/aws-ai-business-strategist/issues/new/choose).

If this helped you prepare, a star helps other candidates find it.

## More free AWS practice

- [SOA-C03 Practice](https://zghanw.github.io/aws-cloudops-engineer-associate/) for the AWS Certified CloudOps Engineer - Associate exam: 325 questions and a timed mock exam, built the same way.
- [SAA-C03 Practice](https://zghanw.github.io/aws-solutions-architect-associate/) for the AWS Certified Solutions Architect - Associate exam: 200 questions and a timed mock exam, built the same way.
- [DVA-C03 Practice](https://zghanw.github.io/aws-developer-associate/) for the AWS Certified Developer - Associate exam: 200 questions and a timed mock exam, built the same way.
- [SCS-C03 Practice](https://zghanw.github.io/aws-security-specialty/) for the AWS Certified Security - Specialty exam: 300 questions and a timed mock exam, built the same way.

## Disclaimer

This is an unofficial study aid, not affiliated with or endorsed by Amazon Web Services. AWS and AWS Certified are trademarks of Amazon.com, Inc. or its affiliates.

## License

[MIT](LICENSE)
