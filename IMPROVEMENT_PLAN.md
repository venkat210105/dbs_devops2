# Improvement Plan (PayPal SDE Java portfolio prep)

Work through one item at a time. Tick the box when done.

## 1. Security: leaked secrets  (DO FIRST)
- [ ] Revoke the Gmail App Password that is hardcoded as a default in `backend/src/main/resources/application.properties` (`spring.mail.password`)
- [x] Remove all secret defaults from `application.properties` (mail password, DB password `universal_pass123`)
- [x] Remove personal email addresses used as defaults (`spring.mail.username`, Resend testing mode address)
- [x] Use environment variables only; document them in `.env.example`
- [ ] Scrub git history (`git filter-repo` or BFG) or start a fresh repo
- [x] Check other files for secrets: `docker-compose.yml`, `application-dev.properties`, `RAILWAY_EMAIL_CONFIG.md`, import scripts

> Still manual: revoke the old Gmail App Password and Google OAuth client secret (they remain in git history), then scrub history.
> Found: `SendGridEmailService.java` is an empty file (also in the original commit), so the backend does not compile. Fix in section 5.

## 2. Rename and clean up
- [ ] Remove all DBS references (folder `DBS-Feedback-System`, two lines in `.gitignore`)
- [ ] Pick one neutral name (e.g. `Universal-Feedback-System`) and use it everywhere
- [ ] Fix `render.yaml` path to match the real folder
- [ ] Delete stray `p.py` and AI-session-log docs (`MIGRATION_SESSION_DOCUMENTATION.md`, `INTEGRATION_COMPLETE.md`, etc.)
- [ ] Fix typo package `excpetion` -> `exception`
- [ ] Delete `TestEntity` and its repository
- [ ] Push to the target branch (repo currently only has `master`)

## 3. Tests (biggest gap: 2 test files for ~4,800 lines)
- [ ] Service-layer unit tests with Mockito (FeedbackService, FeedbackTaskService, SentimentService)
- [ ] Controller tests with MockMvc
- [ ] Repository tests with Testcontainers (MySQL)
- [ ] Target 15-20 meaningful tests, ~70%+ coverage on services
- [ ] Add JaCoCo and a coverage badge in the README

## 4. CI/CD
- [ ] GitHub Actions: build, test, build Docker image on every push/PR
- [ ] Badge in README

## 5. Reduce backend sprawl
- [ ] Keep one email service behind an `EmailService` interface; remove duplicates (Resend / SendGrid / SMTP)
- [ ] Decide which of the 6 services are essential; drop or clearly mark the rest as optional

## 6. Backend depth (what a payments company probes)
- [ ] Pagination and sorting on list endpoints
- [ ] `@Transactional` boundaries where multiple writes happen
- [ ] Idempotent feedback-submit endpoint (idempotency key)
- [ ] Rate limiting on public endpoints
- [ ] Input validation + consistent error responses
- [ ] Be able to explain each design choice and its trade-offs

## 7. README and docs
- [ ] One-page README: what it is, architecture diagram, run steps, API examples
- [ ] Trim or merge the many long docs

## 8. Interview prep
- [ ] Can explain every class and design decision (especially anything AI-generated)
- [ ] Prepare a 2-minute project pitch and answers on scaling, failures, security
