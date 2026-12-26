# Changelog

What changed for the people who use the project. Versions follow [SemVer](https://semver.org).

## 1.2 (2026-12-26)

New pictures for shared links.

- Shared links have a new picture: the page itself above a band with the logo, the name and the address.

## 1.1 (2026-12-07)

The help desk gets a production stack served from one domain, the shared accessibility panel and patched frontend dependencies.

### Highlights
- Production stack served from one domain.
- Shared accessibility panel.
- Frontend npm dependencies updated to clear advisories.
- Favicon and correct page metadata.

### Added
- Production stack served from one domain.
- Shared accessibility panel.
- robots.txt, a sitemap and the Search Console verification file.
- Architecture diagrams and screenshots from the Docker stack.

### Changed
- README opening aligned with the shared format, with a demo.
- Code comments translated to English.

### Fixed
- Missing favicon and page metadata.
- Vulnerable frontend npm dependencies updated.
- Deployment is skipped, not failed, when unconfigured, and names the missing secret.

**Live demo:** https://ithelpdesk.dawidolko.pl (video: https://youtu.be/CjPaI4beypc)

**Full changelog:** https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/compare/ver1.0...ver1.1

## 1.0 (2026-02-15)

First release of the IT help desk system, an ASP.NET Core and Vue app built for the Internet Applications 2 course.

### Highlights
- Ticket handling with filters and validation.
- JWT sign-in.
- Docker Compose with EF Core migrations and automatic seeding.

### Added
- Help desk application with filters and validation.
- JWT authentication and a login section.
- Docker Compose with EF Core migrations and seed data.
- Documentation.

### Fixed
- Start scripts, filters and Docker files.

**Live demo:** https://ithelpdesk.dawidolko.pl (video: https://youtu.be/CjPaI4beypc)

**Full changelog:** https://github.com/dawidolko/ITHelpDeskSystem-Project-ASPNetCore-Vue/commits/ver1.0
