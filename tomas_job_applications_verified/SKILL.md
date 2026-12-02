# Verified Job Applications

## Check the fit first

- Search only for remote roles that pay at least USD 2,000 a month or USD 10 an hour.

- Prefer roles where Spanish is useful and include roles that ask for fluent English, following the user's explicit instruction to declare his English as fluent.

- Include marketing, video editing, social media and community management, AI training, Spanish language evaluation and data annotation.

- Use the CV variant that matches the role language and keep every claim inside what the CV documents.

- Never invent a degree, a tool or experience the user does not have.

- Skip any role that needs a step only the user can do, such as a live video interview, an identity check or reading his own inbox, unless it pays at least USD 30 an hour and fits perfectly.

## Use the route that avoids the failure

- Prefer official public APIs over a browser whenever a board offers one. Greenhouse, Lever and Ashby boards can be read through their public job board APIs with an MCP server such as ats-jobs-mcp or job-board-mcp, with no login, no scraping and no captcha.

- Use JobSpy only for discovery across LinkedIn, Indeed and Glassdoor. It finds and filters postings; it does not apply, and its results still need a live check before reporting a role as open.

- When a browser is unavoidable, use the user's own browser or a persistent profile where the user signed in once, in the pattern of Stagehand, browser-use or Auto-Browser: sign in once, keep the session, and let the user take over live when a site gets brittle.

- Never open a logged in job site in an anonymous cloud browser and expect the user's session to be there. It is not, and that mismatch caused most past blocks.

- Treat a captcha, an identity check and a final submit on a protected form as a human handoff, never as something to defeat. A tool such as job-apply-mcp fills Greenhouse and Lever forms and hands the final click to the user when reCAPTCHA protects the board; copy that pattern.

- When the outcome of a submit is uncertain, never retry it blind. Check the platform's own application list first, because a retry can duplicate the application.

## Apply and prove it

- Complete the application with a personalised message written for that role and that company.

- Record the company name, the role, the requirements, the pay when stated, the work mode, the link and why it fits.

- Count an application as done only when the submission is confirmed with the company name and a link to the posting or the confirmation.

- Report blocked channels plainly and keep working on the others instead of stopping the whole run.

- Report zero confirmed applications as zero and never dress up partial progress as completion.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for reading employer replies and verification codes the user has authorised Muse to resolve.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for the CV files the user keeps there.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
