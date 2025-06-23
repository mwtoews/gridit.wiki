# Pre-release steps
1. Make sure uv is updated
```
uv self update
```
2. Check and/or upgrade pre-commit checks
```
uv run pre-commit autoupdate
uv run pre-commit run --all
```
If there are significant changes, then make a PR, otherwise they can be brought into a release commit.

# Release steps
1. Edit CHANGELOG.md following [Keep a Changelog guidelines](https://keepachangelog.com/) with:
   * Add new version section at top and date with subsections "Added"/"Changed"/"Fixed" as needed
   * Add new version link at bottom with correct compare URL, also modify the link for "Unreleased"
2. Edit CITATION.cff, modify "version" and "date-released" items
3. Create a commit with message, e.g., `git commit -m "RLS: 0.4"`
4. Create a tag, e.g., `git tag 0.4`
5. Do a `git push` and `git push --tags` and observe checks in GitHub
6. In GitHub, draft new release using the existing tag with title, e.g., "Version 0.4" and description from a copy/paste from CHANGELOG.md
7. The workflow should hopefully publish to PyPI. But if not, follow the next section.

# Manual PyPI upload steps

```
rm -rf dist
uv build
uvx twine check --strict dist/*
uvx twine upload dist/*
```