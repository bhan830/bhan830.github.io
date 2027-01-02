---
title: ''
summary: ''
date: 2022-10-24
type: landing
sections:
  - block: intro
    content:
      name: Benjamin Han
      # Typed out one at a time, in a loop
      phrases:
        - UW bioengineering graduate
        - Medical AI builder
        - Data storyteller
        - Mentor to young engineers
        - Quality engineer for medical devices
      next:
        text: About me
        url: '#section-resume-biography-3'
    design:
      background:
        image:
          filename: hero.jpg
          size: cover
          position: 69% bottom
          parallax: false

  - block: resume-biography-3
    content:
      username: me
      # Replaces the name as this section's heading (the intro above shows the name)
      title: About me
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
        highlights: ''
      # Shown under the summary. Remove this list to show the interests from me.yaml instead.
      highlights:
        - value: 200+
          label: complaints investigated and closed per quarter
        - value: 1,000+
          label: purchase and supply records in three Tableau dashboards
        - value: 190K+
          label: engineering records kept under document control
        - value: '3.94'
          label: GPA, master's in bioengineering at UW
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
      view: project-rows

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
