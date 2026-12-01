Compliance Questionnaire Assistant

Status: in progress (started November 2026)

Car makers and suppliers get long cybersecurity questionnaires from customers, and answering them means digging through dense regulations by hand. This project is a small tool that takes a question, finds the clauses of a public regulation that answer it, and drafts a short answer that cites those clauses, so a person can check it quickly instead of starting from zero.

The regulation I'm starting with is UN Regulation No. 155 (vehicle cybersecurity), which is publicly available from UNECE.

How it will work:
1. Load the regulation: read the PDF and pull out the text.
2. Split it into clauses: cut the text into small pieces, each tagged with its clause number.
3. Make it searchable: score the words in each piece (TF-IDF with scikit-learn) so similar text can be matched.
4. Find the right clauses: for a question, return the 3 best-matching pieces.
5. Draft an answer: give the question plus those 3 pieces to an AI model with the rule "answer only from these clauses, cite them, and say so if the answer isn't covered".
6. Test it: write 10 questions where I already know the right clause, and count how often step 4 finds it.

Plan:
[x] Set up the repo and plan
[ ] Steps 1–4: load, split and search the regulation (no AI API needed)
[ ] Step 6: test set of 10 questions and first accuracy count
[ ] Step 5: AI-drafted answers with citations
[ ] Simple page to type a question into
[ ] Write-up: what works, where it fails, and why

Tools:
Python, pypdf, scikit-learn, and later an AI model API (free tier).
