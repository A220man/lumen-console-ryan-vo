# Product development plan

Each round completes one feature or repair. Future items are planned, not implemented claims.

## Current round

continue-implementation

## Roadmap

### continue-implementation — Continue implementation and resolve known failures

Status: done

Acceptance:
- Run checks, fix failures, and implement the next planned feature

Implementation: `backend/tests/conftest.py - fixed asyncio.get_event_loop() to asyncio.get_running_loop() for Python 3.12 compatibility`

Tests: `backend/tests/test_skills.py::test_get_latest_commit_hash_returns_string`, `backend/tests/test_health.py::test_health_check`, `backend/tests/test_skills.py::test_list_skills_requires_auth`, `backend/tests/test_skills.py::test_search_skills_requires_auth`, `backend/tests/test_skills.py::test_install_skill_requires_auth`, `backend/tests/test_skills.py::test_get_lock_file_requires_auth`, `backend/tests/test_skills.py::test_install_from_lock_requires_auth`, `backend/tests/test_skills.py::test_skill_detail_requires_auth`, `backend/tests/test_auth.py::test_login_redirects_to_oidc`, `backend/tests/test_auth.py::test_logout_clears_cookies`, `backend/tests/test_auth.py::test_me_requires_auth`, `backend/tests/test_auth.py::test_health_endpoint`

