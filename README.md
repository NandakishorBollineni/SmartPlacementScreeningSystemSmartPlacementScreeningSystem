# Smart Placement Screening System (SPSS)

A campus placement platform built with Python and Streamlit: students and job descriptions in, resume screening, matching, ranked shortlists, analytics and downloadable reports out. Built on a synthetic dataset of over 10,000 students.

## What it does

- Resume screening and job-description matching, scored per requirement.
- Candidate ranking for a given job description, with the reasons behind each rank.
- Analytics for placement officers: branch-wise and company-wise views, offer counts, package distributions.
- Report generation for a placement drive.
- Multi-page Streamlit interface with separate views for students, recruiters and the placement cell.

## How it is built

- Python and Streamlit for the interface and the pipeline.
- Algorithms written from scratch where the project is about them: merge sort for ranking, binary search and linear search for lookups, set intersection for requirement matching, and a heap for top-K shortlists.
- A generated synthetic dataset, so nothing here is real student data.

## Limits

- The dataset is synthetic. The numbers describe generated students, not a real institution.
- The matching is keyword and rule based, not a trained ranking model.
- No authentication model beyond the demo roles, and no production deployment claims.

## Source and licence

This repository is the public overview of the project: description and licence. The source code is private.

All rights reserved. No permission is granted to copy, modify, distribute, sublicense or reuse the project or the material here without prior written permission. See [LICENSE](LICENSE).
