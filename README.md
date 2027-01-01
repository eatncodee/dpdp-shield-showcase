![DPDP Shield · AI privacy](cover.png)

# DPDP Shield

**Use AI without handing it your customers' personal details.** DPDP Shield finds Indian personal data in a message, hides it before the message reaches an AI, and puts it back in the reply.

![A message with a name, phone number, UPI ID and Aadhaar number on the left, and the same message with placeholders on the right](images/before-and-after.png)

*Invented details, for illustration.*

## Why it matters

People paste Aadhaar numbers, phone numbers and addresses into chats all day. Once that text reaches an AI company, it is out of your hands. Most privacy tools also expect neat English, not the way people in India actually type.

## What it does

- **Understands Hinglish.** It reads English, Hindi and a mix of both, even in one sentence.
- **Catches numbers written as words,** such as "nau aath saat".
- **Covers the details that matter in India:** Aadhaar, PAN, UPI, mobile, bank account, IFSC and email, with names, addresses, birth dates, cards and more when switched on.
- **Keeps replies natural.** The user sees the real details, while the AI gets placeholders for everything Shield finds.
- **Keeps a record** of what was hidden, where the message went and why.
- **Deletes everything it keeps about a person** in one request.
- **Works in the browser too,** with a Chrome extension for ChatGPT.

## Results

Measured on five sealed sets of messages that were never read while improving it: 1,171 personal details of 14 kinds.

| | DPDP Shield | Best of six browser extensions |
|---|---|---|
| Personal details caught | **94.8%** | 70.5% |
| Harmless messages changed | **3.1%** | 40.8% |
| Numbers read aloud caught | **52 of 53** | 0 of 53 |

The test messages were written by AI models, and we made the sets ourselves. "Best" is the extension that caught the most; most of those tools were not made for Hinglish.

## Built with

Go, PostgreSQL, Python, Docker and a Chrome extension.

---

[More projects](https://github.com/eatncodee) · Source code is private.
