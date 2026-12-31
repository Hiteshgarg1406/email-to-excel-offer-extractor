# Email-to-Excel Commercial Offer Extractor

A tool that finds vendor quotations in Outlook, reads the email and its PDF attachments, and logs the key details in one Excel sheet.

I designed and tested it during my 45-day business development internship (June to July 2026) at an industrial automation company.

> This page describes the project only. The code, emails and data are not shared here because they relate to the company's work.

## The problem

Vendor quotations arrived by email, often as PDF attachments. The details had to be found and copied by hand. In a review meeting, the leadership asked for a way to do this automatically, and I volunteered to build it.

## How it works

1. Reads emails from Outlook
2. Picks out likely quotations using keywords
3. Extracts the text from PDF attachments
4. Uses a small AI model running on the same computer to find the details
5. Falls back to fixed text patterns when the AI misses something
6. Removes duplicates and filters out the company's own details
7. Saves everything to Excel, with a backup and a log

**Details it looks for:** vendor name, quotation number, date and project name.

**Why a local AI model:** quotations are confidential, so no commercial data left the computer.

## What I did, and what AI did

- **Me:** worked out what the tool should do, chose what to extract, tested each version, found what was broken and got it fixed, over three versions.
- **AI assistants:** wrote the Python code, based on my instructions and test results.

I am not an experienced Python developer. My part was defining the problem, testing, and pushing it until it worked.

## Tools used

Python, Outlook (win32com), pypdf, pandas, Ollama with Phi-3, regular expressions, Excel

## Limits

- Tested on sample emails, not on the company's live mailbox
- Not rolled out across the company
- Accuracy was not formally measured
- Cannot read scanned PDFs, because there is no OCR yet

## What I would do next

- Run a small pilot on a live mailbox
- Measure how many details it gets right
- Add OCR for scanned PDFs
- Move from desktop Outlook to the Microsoft Graph API

## Contact

Hitesh Garg | [LinkedIn](https://www.linkedin.com/in/hitesh-garg-analytics)
