NEXORA MEET - JaaS integration patch

This patch is based on the project ZIP uploaded in this chat.

Copy the contents of this folder into your project root, preserving folder structure. It contains:
- zoom_project/settings.py
- meetings/views.py
- meetings/templates/meetings/room.html
- requirements.txt
- .gitignore
- .env.example (reference only)

Back up your current settings.py, views.py, room.html, requirements.txt, and .gitignore first. If you changed these files after uploading the ZIP, merge rather than blindly overwrite your changes.

Your real .env belongs in the project root beside manage.py and must contain:
JAAS_APP_ID=your actual App ID
JAAS_API_KEY_ID=your complete Key ID (including /suffix)
JAAS_PRIVATE_KEY_PATH=secrets/jaas_private_key.pk

Place the downloaded private .pk file at:
<project-root>/secrets/jaas_private_key.pk

Do not put the private key in this ZIP, .env, frontend files, or GitHub. The .gitignore update excludes secrets/.

Then from the project root with your virtual environment activated, run:
python -m pip install -r requirements.txt
python manage.py check
python manage.py runserver

The code generates a short-lived RS256 JWT server-side for each logged-in participant and passes it to the JaaS IFrame API. It uses room='*' in the JWT and <App ID>/Nexora_<meeting id> as the JaaS room name.
