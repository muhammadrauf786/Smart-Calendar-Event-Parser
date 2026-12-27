# Smart Calendar Event Parser: Calendar Prompt Sketch, Honest Limits

An Express sketch toward a natural language calendar tool for busy professionals. The plan is paste an unstructured email, extract date, time, location, and intent, and download an exact ICS calendar file for a one click add. The committed code is one POST route that pastes text into a short prompt and returns the model reply as a raw string. A usable event parser is not yet built.

Write-up with honest limits: https://muhammadrauf.com/smart-calendar-event-parser-text-to-ics/

## Honest scope first

This is an educational sketch. Read this before filing a real meeting with it.

- No ICS generation or download exists. The planned ICS package is not a dependency, no calendar content type or attachment response, no event identifier, start, end, or timezone assembly, no preview, edit step, or provider add link.
- No current date, timezone, or locale reaches the model, so relative dates like next Tuesday have no anchor. The browser never captures the reader timezone the plan requires. No duration, all day, or recurrence handling.
- The prompt names no event fields. No structured output, schema, parsing, or validation. Invented years or attendees pass through unchecked. Message text is unfenced and can steer extraction.
- The page has no paste box, button, result area, or short text validation. It says Day 117 and its script only logs a line.
- Whole pasted email goes to a third party model with no length cap, redaction, disclosure, or retention note. Route unauthenticated, no rate limit, timeout, or cost cap. Empty text still bills. Generic error, no logging. Older hardcoded model.
- Test asserts true and checks nothing else.

## Installation

```bash
git clone https://github.com/muhammadrauf786/Smart-Calendar-Event-Parser.git
cd Smart-Calendar-Event-Parser
npm install
# Create a .env file with your OPENAI_API_KEY, then:
npm start
```

## Usage

Start the server and POST a JSON body with a text field to the parse route on port 3000. Treat every reply as an unchecked draft and verify date, time, and timezone by eye. Do not expose the route publicly without authentication and limits.

## Testing

Syntax checks were run on both JavaScript files on 27 December 2026 and passed. The existing test was run and passed, but it only asserts true. No server, browser, calendar app, or model was run. This README is based on a static trace of the committed source.

## Build order

1. Paste box with validation and privacy note.
2. Reader timezone, locale, and current date sent with text.
3. Named event fields, structured output, parse and validate.
4. Preview with assumptions flagged for correction.
5. Real ICS file plus provider add links.
6. All day, recurring, and multi event handling.
7. Authentication, rate limit, timeout, cost cap, real tests.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Every date claim needs a timezone fixture.

## License

MIT, see [LICENSE](LICENSE).
