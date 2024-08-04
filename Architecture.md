## Overview

SeattleMusicScene.info has separate frontend and backend components. The frontend is written
with React + Typescript + Vite + Tailwind, the backend is written in python using django + django rest api.

### Backend Details

The backend serves all api endpoints through the `/api/` urls. Most models have their own individual
endpoints i.e. `/api/events`. There are a few customized endpoints for more specific bits of info, see
`urls.py` for the full list.

Data is imported and created via three major components: the Ingester, the Carpenter, and the Janitor.

The Ingester is responsible for importing raw data from various apis and websites.

The Carpenter constructs well formed objects (Events, Venues, Artists) from the raw data. The Carpenter
also creates open mic events based on the crontabs defined in the OpenMic objects.

The Janitor cleans the final data, currently it performs two operations: Merging Events, and Applying Artists.
In some cases, APIs don't have information about the artists that are playing on a particular event, so we
retroactively apply them based on our list of good artists.

Background tasks are run via the celery scheduler.

## Database Model Graphviz

(As of 2024-08-04)

Interesting database models:

![sms_models](https://github.com/user-attachments/assets/41d85208-3428-4a2d-ac8e-425bbaa285f0)

Various runs:

![sms_runs](https://github.com/user-attachments/assets/18424725-0b79-4f27-aeab-a64bef794900)
