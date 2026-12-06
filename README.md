# CropGround: how much visual evidence do vision-language models need?

Project page (blog-style summary of the benchmark, results and their significance): `index.html`,
served with GitHub Pages.

CropGround indexes every object-hallucination question by how much of the queried object is visible in a crop.
Vision-language models report an object once 2.5–19% of it is visible, need 26–88% (or never get there) for 90%
recall, and hallucinate what lies just outside their view — more so the more of the scene they see.
