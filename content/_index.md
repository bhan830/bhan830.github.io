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
        text: Resume
        url: uploads/resume.pdf
      contact_button:
        text: Contact
        url: '#contact'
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
      title: Let's Connect
      cards:
        - title: Status
          items:
            - value: Available now
              note: Open to full-time roles<br>Replies within 1–2 business days
              status: available   # available (green, pulsing) or unavailable (grey); update when this changes
        - title: Reach me
          items:
            - label: Email
              value: benjaminhan830@gmail.com
              url: mailto:benjaminhan830@gmail.com
              icon: envelope
              copy: benjaminhan830@gmail.com
            - label: LinkedIn
              value: in/benjaminhan830
              url: https://www.linkedin.com/in/benjaminhan830/
              icon: brands/linkedin
            - label: GitHub
              value: bhan830
              url: https://github.com/bhan830
              icon: brands/github
        - title: Career interests
          items:
            - value:
                - Medical Device Quality Engineering
                - Clinical AI Validation & Testing
                - Healthcare Data Analytics
              icon: briefcase
        - title: Location
          items:
            - value: Seattle, WA
              note: Pacific Northwest preferred<br>Open to on-site and hybrid roles<br>Pacific Time (PT)
              icon: map-pin
      form:
        title: Send a Message
        action: https://docs.google.com/forms/d/e/1FAIpQLSfQR0Yt_rB9nPYKYYcmHo8peKbkBoG3O-WfrkEw27A9iMsU1w/formResponse
        fields:
          name: entry.1136842921
          email: entry.415709278
          message: entry.527173133
---
