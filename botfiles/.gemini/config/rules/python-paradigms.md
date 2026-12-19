---
trigger: glob
globs: "*.py, pyproject.toml"
description: "Python personal defaults for lockfile-based runners, strict typing, immutability, and async hygiene."
---

# Python Rules

* **Environment & runner detection:**
  * If `uv.lock` exists, always use `uv` (`uv run`, `uv add`, `uv sync`).
  * If `poetry.lock` exists, always use `poetry`.
  * Define dependencies and tool config declaratively in `pyproject.toml` (no `setup.py`).
* **Typing & style:** Annotate all function/method parameters and return types using modern syntax (`int | None`, `list[str]`). Avoid `Any` (use `Protocol`, `TypeVar`, or `typing.cast` at untyped boundaries). Use Google-style docstrings.
* **State & resources:** Prefer `frozen=True` dataclasses or `NamedTuple` for config/value objects. Use `with`/`async with` for all I/O. Never use mutable default arguments.
* **Errors & logging:** Avoid bare `except:` and broad `except Exception:` (except at top-level task/worker boundaries that log with `logger.exception` and re-raise or handle explicitly). Chain exceptions with `raise ... from err`. Use `logging`/`structlog`, not `print()`.
* **Async:** Never block an `async def` event loop with sync I/O or CPU work—offload via `asyncio.to_thread`. Manage concurrent tasks with `asyncio.TaskGroup` or explicit awaiting.
