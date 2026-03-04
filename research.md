# Project Research & Status

## Goal

Build a personal blog using Django. The app lets an author write and publish posts via the Django admin, and readers can browse the post list and read individual posts on the public-facing site. The project is set up for deployment on Railway (or any Heroku-compatible platform).

---

## Commit History

| Commit | Description |
|--------|-------------|
| `adce58c` | Initial Django project scaffold (`myproject` + `core` app, settings wired for Railway/Heroku with `dj-database-url`, `python-decouple`, `whitenoise`, `gunicorn`) |
| `b821cc4` | Basic blog structure — `Post` model, admin, list/detail views, URL routing, HTML templates, initial migration |

---

## Architecture

```
django-with-claude/
├── manage.py
├── requirements.txt          # pinned deps (Django 6, gunicorn, whitenoise, psycopg2, etc.)
├── runtime.txt               # python-3.12.3
├── Procfile                  # web: gunicorn myproject.wsgi --log-file -
│
├── myproject/                # Django project config
│   ├── settings.py           # env-based config (SECRET_KEY, DEBUG, DATABASE_URL, ALLOWED_HOSTS)
│   ├── urls.py               # root URL conf — admin + core app
│   ├── wsgi.py
│   └── asgi.py
│
└── core/                     # main application
    ├── models.py             # Post (title, slug, author→User, body, status, timestamps)
    ├── admin.py              # PostAdmin with list display, filters, search, auto-slug
    ├── views.py              # post_list, post_detail
    ├── urls.py               # app_name='core'; '' → post_list, '<slug>/' → post_detail
    ├── apps.py
    ├── tests.py
    ├── migrations/
    │   └── 0001_initial.py   # Post model migration
    └── templates/
        ├── base.html         # shared layout (header, footer, inline styles)
        └── core/
            ├── post_list.html    # homepage; lists published posts with truncated preview
            └── post_detail.html  # full post page
```

### Key design decisions

- **Single app (`core`)** — keeps things simple while the project is small.
- **`Post.status`** — `draft` / `published` flag; only published posts appear publicly. Set via admin.
- **Slug auto-generation** — `Post.save()` calls `slugify(title)` if no slug is set.
- **Templates use `APP_DIRS=True`** — Django finds templates inside each app's `templates/` folder automatically; no `DIRS` configuration needed.
- **Static files** — served by `whitenoise` in production; `STATIC_ROOT` points to `staticfiles/`.
- **Database** — SQLite locally, PostgreSQL in production via `DATABASE_URL` env var (`dj-database-url`).

---

## Roadmap (possible next steps)

- [ ] **Tags / categories** — `Tag` model with M2M on `Post`; filter by tag on list view
- [ ] **Pagination** — paginate `post_list` with Django's `Paginator`
- [ ] **RSS feed** — `django.contrib.syndication` for `/feed/`
- [ ] **SEO meta** — per-post `meta_description` field; inject into `<head>` via template block
- [ ] **Static CSS file** — extract inline styles from templates into `core/static/core/style.css`
- [ ] **Image / cover photo** — optional `cover` image field on `Post` (needs media file handling)
- [ ] **Comments** — simple `Comment` model linked to `Post`, moderated via admin
- [ ] **Search** — basic full-text search over title + body using `icontains` or PostgreSQL `SearchVector`
- [ ] **About page** — static `FlatPage` or a simple dedicated view
- [ ] **Deployment checklist** — `CSRF_TRUSTED_ORIGINS`, `SECURE_SSL_REDIRECT`, `SESSION_COOKIE_SECURE` for production
