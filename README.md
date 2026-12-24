# Teacharcha

Teacharcha is a space for teachers to share their thoughts, ideas and resources.
It is maintained by Vicharanashala, the Lab for Education Design at IIT Ropar.

**Website:** https://vicharanashala.github.io/teacharcha/

## Why it exists

Teachers learn a great deal from one another, yet much of that learning stays inside
one staffroom or one programme. Teacharcha gives it a place to live and be found.

## What it will hold

The site will grow in stages:

1. **Now:** writing and resources added by the lab team.
2. **Next:** resources that teachers build or revise in the lab's programmes, credited
   to the teacher and their institution.
3. **Later:** a podcast, and lab videos that suit Teacharcha better than the lab's
   other programmes.

For now Teacharcha sits alongside the lab website at https://vicharanashala.ai.
It may become a website of its own later.

## Who looks after it

The lab team maintains the site and decides what goes on it. If you would like to
suggest a resource, contact the lab through https://vicharanashala.ai/contact/.

## How the site is built

This is a simple website, not an app. It uses Jekyll, the same tool as the lab
website, and GitHub publishes it automatically.

| To change... | Edit this file |
|---|---|
| The projects shown | `_data/projects.yml` (steps are at the top of that file) |
| The readings shown | one file per reading in `_resources/` (copy `_copy-me.md`; steps are inside) |
| The visit counter | `goatcounter` in `_config.yml` |
| The people who run circles | `_data/circles.yml` |
| The Circles page | `circles.html` (its form link is `circles_form` in `_config.yml`) |
| GuruSetu and CBPAI on Trainings | `_data/training.yml` |
| The home page | `index.html` |
| The About page | `about.md` |
| The menu at the top | `_includes/header.html` |
| The site title and description | `_config.yml` |
| Colours, header and footer | `assets/css/frame.css` |
| The look of Home, Situations, Circles and stories | `assets/css/` (`mist.css` is shared; each page has its own small file) |
| The look of Trainings, Projects, Community and About | `_sass/teacharcha.scss` |

Changes to `main` appear on the website within a few minutes.

Teacharcha has had its own mist blue look since December 2026. `_sass/minima.scss` was
first copied from the lab website and is still used by Trainings, Projects, Community and About.
