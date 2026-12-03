---
title: ''
summary: ''
date: 2022-10-24
type: landing
sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: View Resume
        url: uploads/resume.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: resume-experience
    id: experience
    content:
      username: me
    design:
      date_format: 'January 2006'
      is_education_first: false

  - block: tech-stack
    id: skills
    content:
      title: Technical Skills
      username: me
    design:
      style: grid

  - block: collection
    id: projects
    content:
      title: Featured Projects
      filters:
        folders:
          - projects
      sort_ascending: true
    design:
      view: article-grid
      fill_image: false
      columns: 3
      show_date: false
      show_read_time: false
      show_read_more: false

  - block: contact-strip
    id: contact
    content:
      title: Let's connect
      text: Open to quality engineering, medical device, and healthcare data analytics roles.
      buttons:
        - text: Email me
          url: mailto:benjaminhan830@gmail.com
          icon: envelope
          primary: true
        - text: LinkedIn
          url: https://www.linkedin.com/in/benjaminhan830/
          icon: brands/linkedin
        - text: Resume
          url: uploads/resume.pdf
          icon: document-arrow-down
---
