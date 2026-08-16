# UrbanFix

<div align="center">
<kbd>
	<img src="urbanfix%20report%20data/SS/welcome.png" width="100%" alt="UrbanFix welcome screen" />
</kbd>
<h1>UrbanFix</h1>
<p><i>A Django-based local service marketplace for homeowners, providers, and administrators.</i></p>
<p>
	UrbanFix helps users browse services, view gig details, create bookings, manage provider profiles, and handle the full service workflow in one platform.
</p>

</div>

## Overview

UrbanFix is a web application built with Django for discovering and managing local services such as mobile repair, AC service, plumbing, and related home support. The system supports three roles: homeowners, service providers, and administrators.

## Key Features

- Public service browsing and top-rated service discovery
- Homeowner login, profile management, and booking flow
- Provider account creation, dashboard, and gig management
- Gig detail pages with service information and booking actions
- Admin-side moderation and platform oversight

## Tech Stack

- Python
- Django
- SQLite
- HTML, CSS
- Django templates

## Screenshots

<div align="center">
	<table>
		<tr>
			<td align="center"><img src="urbanfix%20report%20data/SS/welcome.png" width="260" alt="Welcome screen" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/welcome1.png" width="260" alt="Welcome screen 2" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/login.png" width="260" alt="Login screen" /></td>
		</tr>
		<tr>
			<td align="center"><img src="urbanfix%20report%20data/SS/home_owner_login.png" width="260" alt="Homeowner login" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/dashboard.png" width="260" alt="Dashboard" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/provider_page.png" width="260" alt="Provider page" /></td>
		</tr>
		<tr>
			<td align="center"><img src="urbanfix%20report%20data/SS/browse_services.png" width="260" alt="Browse services" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/top_rated_services.png" width="260" alt="Top rated services" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/detail_page.png" width="260" alt="Detail page" /></td>
		</tr>
		<tr>
			<td align="center"><img src="urbanfix%20report%20data/SS/profile.png" width="260" alt="Profile screen" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/my_gigis.png" width="260" alt="My gigs screen" /></td>
			<td align="center"><img src="urbanfix%20report%20data/SS/provider_account%20create.png" width="260" alt="Provider account create screen" /></td>
		</tr>
	</table>
</div>

## Setup

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Notes

The full project documentation in [report.md](report.md) and [pages.md](pages.md) describes the complete workflow, page structure, and implementation details.
