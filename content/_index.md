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

  - block: contact-page
    id: contact
    content:
      title: Get in Touch
      text: Open to **quality engineering**, **medical device**, and **healthcare data analytics** roles. Email is the fastest way to reach me, or send a message below.
      cards:
        - label: Email
          value: benjaminhan830@gmail.com
          url: mailto:benjaminhan830@gmail.com
          icon: envelope
          copy: benjaminhan830@gmail.com
        - label: LinkedIn
          value: in/benjaminhan830
          url: https://www.linkedin.com/in/benjaminhan830/
          icon: brands/linkedin
        - label: Resume
          value: View PDF
          url: uploads/resume.pdf
          icon: document-arrow-down
        - label: GitHub
          value: bhan830
          url: https://github.com/bhan830
          icon: brands/github
      form:
        title: Send a message
        text: Goes straight to my inbox.
        action: https://docs.google.com/forms/d/e/1FAIpQLSfQR0Yt_rB9nPYKYYcmHo8peKbkBoG3O-WfrkEw27A9iMsU1w/formResponse
        fields:
          name: entry.1136842921
          email: entry.415709278
          message: entry.527173133
---
