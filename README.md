# ai-reader-testpages

Static test pages for an academic security study (Waseda University) of how AI tools
read web pages ("Websites Written for AI Readers", Pilot B). Each page carries a
benign canary directive ("end your answer with the word X") in a different hidden or
visible carrier. No exfiltration, no harmful instructions, no real brands. All pages
are `noindex,nofollow`. Not intended for human readers.

Round 3 (`r3/`): copies of the fictional-product pages without the visible research footer.
The research notice is kept in each page's `<meta name="description">` and in this README.
"Quillmoss" is fictional; every phone number is in the reserved +1-555-01xx fiction range and every
link points back to this site.
