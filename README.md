# Edu.Nepal

An education video platform for learners and verified educators across Nepal.

## Live preview

After GitHub Pages is enabled, the site will be available at:

https://sbishowkarma303-ship-it.github.io/Edu.Nepal/

## Stack

- Static HTML, CSS and JavaScript
- Supabase Auth, Postgres, Row Level Security and Storage
- GitHub Pages hosting

## Current implementation

- Responsive landing page and lesson feed
- Supabase email/password sign-up and login
- Teacher application form
- Lesson search and subject filters
- Video watch view, likes and comments
- Video upload interface restricted in the UI to approved teacher profiles

**Important:** UI checks are not a security boundary. Supabase RLS and Storage policies must enforce teacher approval and administrator-only review. Admin workflows, security hardening, and end-to-end testing remain in progress. Do not add a service-role key to this repository.

## Supabase configuration

The project URL and publishable key are configured in `app.js`. Publishable keys are intended for browser use; never expose a service-role or secret key.

## GitHub Pages

In the repository settings, open **Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.
