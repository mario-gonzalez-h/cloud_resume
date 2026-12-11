# Frontend Technical Specification

- Create a static website that serves an html resume

## Resume Format Considerations

- I live in Dallas and resumes in pdf format are supposed to exclude personal sensitive information. eg. Age 

- I'm going to use the Harvard Resume Template format as the basis of my resume [Harvard Resume Format](https://docs.google.com/document/d/1BUSdDKfOXKW60D_JzOMa2tWR-XG7chTPaOq_aI_5dIk/edit?tab=t.0)

### Harvard Resume Format Generation

I know HTML well, so I will let GenAI do the heavy lifting and generate the HTML and possibly CSS and from there I will manually refactor the code to preferred standard. 

Prompt to Claude
'''text
Create a one page resume website in a HTML with no CSS framework inside. Use the least amount of css tags.
Sections: About, Experience, Skills, Certifications, Contact.
Clean, mobile-friendly, with placeholder text I can replace.
'''

Image provided to LLM:
![](frontend\docs\harvard_resume_format.png)

This is [generated output](frontend\docs\12.07.2026_resume_minimal.html) which I will refactor.

## HTML Adjustments

- Because we will be applying mobile styling to our website, we'll include the viewport meta tag width=device-width so mobile styling scales normally.
- We'll extract our styles into their own stylesheet after we are happy with our HTML markup.
- We'll simplify our HTML markup CSS selectors to be as minimal as possible.

## Resume Website

I updated `index.html` from the first screenshot style version: it now holds my real resume, uses a beginner friendly structure, and still has no framework and only a little CSS.

I made a few changes from that version:

- I replaced the placeholder text with the content of `Resume.pdf`.
- I organized the page with `header`, `article` and `section` tags, and gave each entry the same `item`, `info` and `details` blocks.
- I added closing comments such as `<!-- item -->` so it's easier to see where each block ends.
- I put locations in `location` and dates in `duration`.
- I renamed the sections to Work Experience, Education & Certifications, and Technologies & Languages, with experience first.
- I removed High School and Leadership & Activities, which aren't in my resume.