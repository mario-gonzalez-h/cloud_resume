# Frontend Technical Specification

- Create a static website that serves an html resume

## Resume Format Considerations

- I live in Dallas and resumes in pdf format are suppose to exclude personal sensitive information. eg. Age 

- I'm going to use the Harvart Resume Template format as the basis of my resume [Harbard Resume Format](https://docs.google.com/document/d/1BUSdDKfOXKW60D_JzOMa2tWR-XG7chTPaOq_aI_5dIk/edit?tab=t.0)

### Harvard Resume Format Generation

I know HTML well, so I will let GenAI do the heavy lifting and generate the HTML and possibly CSS and from there I will manually refactor the code to preferred standard. 

Prompt to Claude
'''text
Create a one page resume website in a HTML with no CSS framework inside. Use the lease amount of css tags.
Sections: About, Experience, Skills, Certifications, Contact.
Clean, mobile-friendly, with placeholder text I can replace.
'''

Image provided to LLM:
![](frontend\docs\harvard_resume_format.png)

This is [generated output](frontend\docs\12.07.2026_resume_minimal.html) which I will refator.

## HTML Adjustments

- Because we will be applying mobile styling to our website, we'll include the viewport meta tag width=device-width so mobile styling scales normally.
- We'll extract our styles into their own stylesheet after we are happy with our HTML markup.
- We'll simplify our HTML markup CSS selectors to be as minimal as possible.