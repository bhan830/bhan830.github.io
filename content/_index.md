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
      show: experience
    design:
      date_format: 'January 2006'

  - block: collection
    id: projects
    content:
      title: Projects
      filters:
        folders:
          - projects
      sort_ascending: true
    design:
      view: project-rows

  - block: tech-stack
    id: skills
    content:
      title: Skills
      username: me

  # Same block, showing only the degrees. The menu links to #education inside it.
  - block: resume-experience
    id: education-section
    content:
      username: me
      show: education
    design:
      date_format: 'January 2006'

  - block: contact-page
    id: contact
    content:
      title: Contact
      cards:
        - items:
            - label: Email
              value: benjaminhan830@gmail.com
              note: Fastest way to reach me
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
        - items:
            - label: Looking for
              value: Full-time quality engineering roles in medical devices
              icon: briefcase
            - label: Location
              value: Seattle, WA
              note: Open to on-site and hybrid roles
              icon: map-pin
      form:
        title: Send a Message
        action: https://docs.google.com/forms/d/e/1FAIpQLSfQR0Yt_rB9nPYKYYcmHo8peKbkBoG3O-WfrkEw27A9iMsU1w/formResponse
        fields:
          name: entry.1136842921
          email: entry.415709278
          message: entry.527173133
---
