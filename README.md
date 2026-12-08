# Glassdoor MCP Server

<!-- mcp-name: com.hasdata/glassdoor -->

A hosted [Glassdoor MCP server](https://hasdata.com/mcp/glassdoor?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp&utm_content=readme-intro) that gives Claude, Cursor, Windsurf and any other MCP client three read-only Glassdoor tools. Search job listings by keyword and location, read one posting in full with the employer rating, the salary figure and its provenance, and pull a company's employee reviews with its rating breakdown, all as structured JSON, with no Glassdoor partner account and nothing to host.

It reads public Glassdoor job and company review pages. Job search runs on the US site and 22 regional ones, and reviews can be filtered to one of seven languages.

**1,000 free credits every month, no card required**, which is 100 Glassdoor calls at the 10-credit rate.

```
https://mcp.hasdata.com/mcp?apis=glassdoor
```

[![Glama score](https://glama.ai/mcp/servers/HasData/glassdoor-mcp/badges/score.svg)](https://glama.ai/mcp/servers/HasData/glassdoor-mcp)
[![tool contract](https://github.com/HasData/glassdoor-mcp/actions/workflows/contract.yml/badge.svg)](https://github.com/HasData/glassdoor-mcp/actions/workflows/contract.yml)
[![MCP](https://img.shields.io/badge/MCP-remote%20%7C%20streamable%20HTTP-6366f1?style=flat-square)](https://mcp.hasdata.com/mcp?apis=glassdoor)
[![Tools](https://img.shields.io/badge/tools-3-10b981?style=flat-square)](#tools)
[![npm](https://img.shields.io/npm/v/@hasdata/glassdoor-mcp?style=flat-square&logo=npm&label=npm&color=cb3837)](https://www.npmjs.com/package/@hasdata/glassdoor-mcp)
[![PyPI](https://img.shields.io/pypi/v/hasdata-glassdoor-mcp?style=flat-square&logo=pypi&logoColor=white&label=PyPI&color=3775a9)](https://pypi.org/project/hasdata-glassdoor-mcp/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

## Contents

- [What you need](#what-you-need)
- [Quick start](#quick-start)
- [Example prompts](#example-prompts)
- [Tools](#tools)
- [Prompts and resources](#prompts-and-resources)
- [Errors and failure paths](#errors-and-failure-paths)
- [Pricing, free tier and limits](#pricing-free-tier-and-limits)
- [Tool selection](#tool-selection)
- [How it compares](#how-it-compares)
- [FAQ](#faq)
- [HasData links](#hasdata-links)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## What you need

An MCP client and a HasData API key from the [dashboard](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp), free to create with no card, and the free tier covers about 100 calls a month at the 10-credit rate. This is a remote server, so the simplest path is a URL and an `x-api-key` header, with no container to run. A client that only speaks stdio reaches it through a thin launcher, published as `@hasdata/glassdoor-mcp` on npm and `hasdata-glassdoor-mcp` on PyPI, shown below.

## Quick start

The server URL is the same for every client. We run it hands-on in Claude Code and Claude Desktop. The other blocks follow each client's own documented format for a remote server.

| Field | Value |
| :--- | :--- |
| URL | `https://mcp.hasdata.com/mcp?apis=glassdoor` |
| Transport | HTTP, streamable |
| Auth header | `x-api-key: HASDATA_API_KEY` |

Clients with OAuth support can add the same URL as a connector and sign in without putting a key in a config file.

<details>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http glassdoor "https://mcp.hasdata.com/mcp?apis=glassdoor" \
  --header "x-api-key: HASDATA_API_KEY"
```

</details>

<details>
<summary><b>Claude Desktop</b></summary>

Settings, then Connectors, then Add custom connector, then paste `https://mcp.hasdata.com/mcp?apis=glassdoor` and sign in.

For the config-file route, Claude Desktop loads only local (stdio) servers, so it reaches a remote server through a stdio launcher. The `@hasdata/glassdoor-mcp` package is that launcher, and it reads the key from the environment. Add this to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "glassdoor": {
      "command": "npx",
      "args": ["-y", "@hasdata/glassdoor-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_KEY" }
    }
  }
}
```

For Python instead of Node, swap the launcher for the PyPI package, which `uvx` runs without a manual install:

```json
{
  "mcpServers": {
    "glassdoor": {
      "command": "uvx",
      "args": ["hasdata-glassdoor-mcp"],
      "env": { "HASDATA_API_KEY": "YOUR_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Cursor</b></summary>

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "glassdoor": {
      "url": "https://mcp.hasdata.com/mcp?apis=glassdoor",
      "headers": { "x-api-key": "HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>Windsurf</b></summary>

`~/.config/devin/mcp_config.json` for every project, or `.devin/mcp_config.json` in one project. The remote server goes under `serverUrl`:

```json
{
  "mcpServers": {
    "glassdoor": {
      "serverUrl": "https://mcp.hasdata.com/mcp?apis=glassdoor",
      "headers": { "x-api-key": "HASDATA_API_KEY" }
    }
  }
}
```

</details>

<details>
<summary><b>VS Code</b></summary>

`.mcp.json` at the workspace root, or `~/.copilot/mcp-config.json` for every workspace:

```json
{
  "mcpServers": {
    "glassdoor": {
      "type": "http",
      "url": "https://mcp.hasdata.com/mcp?apis=glassdoor",
      "headers": { "x-api-key": "HASDATA_API_KEY" }
    }
  }
}
```

</details>

## Example prompts

Each of these lands on one tool, or on two in sequence when the second needs the URL or the employer id the first returns.

- Find data engineer roles in Austin, TX and show me only the ones where the employer stated the salary.
- What is the median posted salary for this role in Austin, and how many postings did that come from?
- Read this Glassdoor posting in full and list the required qualifications.
- Which companies hiring for this role have an employer rating above 4?
- Show me postings for this role added in the last week, sorted by recency.
- Compare posted salaries for this role on the UK and the German Glassdoor sites.
- Pull the 50 newest reviews for Glassdoor employer 9079 and summarise what current employees say about work-life balance.
- What do reviews that mention remote work say about this company, and how does its senior management score compare with its overall rating?
- Find data engineer roles in Austin, TX, then read the latest reviews of the three highest-rated employers on that page.

A prompt that names a role goes to the listing tool, and reading the full description takes a second call per posting. The listing already carries the salary, the employer rating and the skills, so a comparison across many roles needs one call rather than one per posting.

A prompt that names a company goes to the reviews tool once the agent has the employer id. That id is the number after `E` in a Glassdoor company URL, and every posting on a listing page carries it as `employer.id`. One reviews call returns up to 100 reviews for 10 credits, so the first two review prompts above are one call each. The last one is four calls and 40 credits, one listing page and then one reviews call per employer.

## Tools

| Tool | What it returns |
| --- | --- |
| `hasdata_glassdoor_job_getJobDetails` | Job title, company name and rating, location, salary estimate, employment type, posted date, full job description, qualifications/benefits, and apply link. 10 credits a call |
| `hasdata_glassdoor_listing_getJobListings` | An array of jobs with title, company, location, salary estimate, posted date, job URL, and jobId, plus the next page token. 10 credits a call |
| `hasdata_glassdoor_reviews_getGlassdoorReviews` | A page of a company's employee reviews with pros, cons, the overall rating and six category ratings, plus the company's aggregate ratings and rating distribution. 10 credits a call |

Three tools, 10 credits per successful call.

### Get Glassdoor job listings

[`hasdata_glassdoor_listing_getJobListings`](https://docs.hasdata.com/apis/glassdoor/listing?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)

A page of postings for a role in a place, 30 to a page.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `keyword` | string | yes | The role to search for, such as `data engineer` |
| `location` | string | yes | Where to search, such as `Austin, TX` |
| `sort` | string | | `relevant` or `recent` |
| `domain` | string | | One of 22 regional Glassdoor sites |
| `datePosted` | number | | Only jobs posted within this many days, one of `1`, `3`, `7`, `14` and `30` |
| `radius` | number | | Search radius around the location in miles, one of `0`, `5`, `10`, `15`, `25`, `50` and `100`. `0` keeps only jobs in the location itself, and Glassdoor uses 25 when it is not set |
| `minSalary` | number | | Lower bound of the yearly pay range. A job stays when its pay range overlaps the requested one, and jobs without a pay estimate drop out once a salary filter is set |
| `maxSalary` | number | | Upper bound of the yearly pay range, greater than `minSalary`. It also works on its own |
| `minRating` | number | | `1`, `2`, `3` or `4`. Keeps jobs from companies rated at least that high. Glassdoor applies it approximately, so a company rated slightly lower can still appear |
| `easyApplyOnly` | boolean | | Only jobs that can be applied to directly on Glassdoor |
| `remoteOnly` | boolean | | Only remote jobs |
| `nextPageToken` | string | | Cursor for the next page, taken from the previous response. It keeps the filters of the search it came from |

Returns `searchInformation` with `totalResults` and the Glassdoor URL behind the query, a `jobs` array, and `pagination`.

Each posting carries `title`, `id`, `url`, `location`, `ageInDays`, `sponsored`, a `skills` array, a `description` snippet, a `salary` object and an `employer` object with its own `id`, `rating` and `logoUrl`. That `employer.id` is the number the reviews tool takes as `employerId`.

The `salary` object is the reason this tool is worth more than a job board feed. It reports `min`, `median`, `max`, `currency`, `period` and, decisively, `source`, which is either `EMPLOYER_PROVIDED` or `ESTIMATED`. The first is a figure the employer published, the second is Glassdoor's own model. In the sample below, 19 of 30 postings were employer-provided and 10 estimated.

```json
{
  "title": "Data Engineer",
  "id": 1010220057561,
  "url": "https://www.glassdoor.com/job-listing/data-engineer-esc-region-xiii-JV_IC1139761_KO0,13_KE14,29.htm?jl=1010220057561",
  "location": "Austin, TX",
  "ageInDays": 36,
  "sponsored": false,
  "skills": ["Azure", "Customer service", "System design"],
  "salary": {
    "currency": "USD",
    "period": "ANNUAL",
    "min": 82572,
    "median": 82572,
    "max": 82572,
    "source": "EMPLOYER_PROVIDED"
  },
  "employer": {
    "id": 477452,
    "name": "Education Service Center Region XIII",
    "shortName": "ESC Region XIII",
    "rating": 4.2,
    "sponsored": false
  }
}
```

### Get Glassdoor job details

[`hasdata_glassdoor_job_getJobDetails`](https://docs.hasdata.com/apis/glassdoor/job?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)

One posting in full, by its Glassdoor URL.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `url` | string | yes | The posting URL, as the listing tool returns it |

Returns a `job` object. On top of the title, salary and employer the listing already gave you, it adds the full `description` as plain text, the same text as `descriptionHtml`, a `requirements` object holding `educationRequirements` and an `experienceRequirements` array, an `address` object with coordinates, `datePosted`, and an `expired` flag.

```json
{
  "title": "Data Engineer",
  "employer": {
    "name": "ESC Region XIII",
    "url": "https://www.glassdoor.com/Overview/Working-at-ESC-Region-XIII-EI_IE477452.11,26.htm"
  },
  "address": {
    "country": "United States",
    "region": "Texas",
    "city": "Austin, TX",
    "latitude": 30.26694,
    "longitude": -97.74278
  },
  "requirements": {
    "educationRequirements": "Bachelor's degree",
    "experienceRequirements": ["Azure", "Customer service", "System design", "Windows", "SQL", "AWS"]
  },
  "salary": {
    "payCurrency": "USD",
    "period": "ANNUAL",
    "min": 82572,
    "median": 82572,
    "max": 82572,
    "source": "EMPLOYER_PROVIDED"
  },
  "datePosted": "2026-09-03T00:00:00",
  "ageInDays": 36,
  "expired": false
}
```

### Get Glassdoor reviews

[`hasdata_glassdoor_reviews_getGlassdoorReviews`](https://docs.hasdata.com/apis/glassdoor/reviews?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)

A page of a company's employee reviews, by its Glassdoor employer id.

| Parameter | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `employerId` | number | yes | The number after `E` in a Glassdoor company URL, `9079` in `glassdoor.com/Reviews/Google-Reviews-E9079.htm`. The listing tool returns it as `employer.id` on every posting |
| `sortBy` | string | | `mostRelevant`, `newest`, `oldest`, `highestRating` or `lowestRating` |
| `q` | string | | Only reviews that mention this keyword, such as `remote` |
| `rating` | number | | Only reviews rated at least this many stars overall, from `1` to `5`. `4` returns 4- and 5-star reviews |
| `employmentStatus__` | array of strings | | Any of `fullTime`, `partTime`, `contract`, `intern` and `freelance`, combined with OR. Defaults to `fullTime` and `partTime` |
| `currentEmployees` | boolean | | Only reviews by people who still work at the company |
| `jobTitle` | string | | Only reviews by people with this job title, such as `Software Engineer` |
| `page` | number | | Page number, starting at `1` |
| `num` | number | | Reviews per page, from `1` to `100`. A call without it returns ten |
| `language` | string | | Review language, one of `en`, `fr`, `de`, `es`, `pt`, `it` and `nl` |

Returns an `employer` object, `searchInformation` with `totalResults`, a `reviews` array and `pagination`.

The `employer` object carries `id`, `name`, `logoUrl`, `reviewsCount`, a `ratings` object and a `ratingDistribution` array. `ratings` holds the overall score and six category scores on the five-star scale, plus `ceoApproval`, `recommendToFriend` and `businessOutlook` as shares between 0 and 1. `ratingDistribution` counts the reviews at each star level for the overall score and for every category. A rating comparison between companies needs nothing beyond this object.

Each review carries `reviewId`, `title`, `date`, `currentEmployee`, `lengthOfEmployment`, `pros`, `cons`, an overall `rating`, a `ratings` object with the six category scores, `helpfulCount` and an `employerResponses` array. `jobTitle`, `location`, `employmentStatus`, `adviceToManagement`, `recommendToFriend`, `ceoApproval` and `businessOutlook` arrive on some reviews and not on others. `recommendToFriend` is a boolean, `ceoApproval` reads `approve`, `disapprove` or `noOpinion`, and `businessOutlook` reads `positive`, `neutral` or `negative`.

Paging is by number. `pagination.nextPage` names the next page while there is one, and the last page carries only `currentPage`.

> `searchInformation.totalResults` counts the reviews that match the filters, and contract, intern and freelance reviews stay out unless `employmentStatus__` asks for them. It usually sits below `employer.reviewsCount` even on a call with no filters. The call behind the sample below reported 51,379 against 74,332.

```json
{
  "employer": {
    "id": 9079,
    "name": "Google",
    "reviewsCount": 74332,
    "ratings": {
      "overall": 4.3,
      "careerOpportunities": 4.2,
      "compensationAndBenefits": 4.5,
      "cultureAndValues": 4.2,
      "diversityAndInclusion": 4.3,
      "seniorManagement": 3.8,
      "workLifeBalance": 4.2,
      "ceoApproval": 0.83,
      "recommendToFriend": 0.87,
      "businessOutlook": 0.82
    }
  },
  "searchInformation": { "totalResults": 51379 },
  "reviews": [
    {
      "reviewId": 106263419,
      "title": "Strong engineering culture but slow decision-making processes",
      "date": "2026-11-09T14:08:57.910",
      "jobTitle": "Software Engineer",
      "currentEmployee": true,
      "employmentStatus": "fullTime",
      "location": "San Francisco, CA",
      "lengthOfEmployment": 4,
      "pros": "Strong engineering culture and very capable colleagues.",
      "cons": "Large organization, so decisions can be slow and need alignment across many teams.",
      "rating": 4,
      "ratings": {
        "careerOpportunities": 5,
        "compensationAndBenefits": 5,
        "cultureAndValues": 3,
        "diversityAndInclusion": 5,
        "seniorManagement": 2,
        "workLifeBalance": 4
      },
      "helpfulCount": 1
    }
  ],
  "pagination": { "currentPage": 1, "nextPage": 2 }
}
```

## Prompts and resources

The server exposes 8 resources, one per parameter whose accepted values are a fixed list. Reading one is cheaper than learning the vocabulary from a rejected call, and it costs no credits. Each URI is `hasdata://glassdoor/<parameter>`.

| Parameter | Values | What it selects |
| --- | ---: | --- |
| `sort` | 2 | The sorting option for the search results. |
| `domain` | 22 | The domain of the Glassdoor site (optional). |
| `datePosted` | 5 | Returns only jobs posted within the given number of days. |
| `radius` | 7 | Search radius around the location, in miles. `0` keeps only jobs in the location itself. Glassdoor uses 25 miles when this is not set. |
| `minRating` | 4 | Returns jobs from companies rated at least this high. Glassdoor applies the filter approximately, so a few companies rated slightly below the value can appear. |
| `sortBy` | 5 | Review order. |
| `employmentStatus__` | 5 | Only reviews by people with these employment types. Multiple values are combined with OR. Defaults to `fullTime` and `partTime`. |
| `language` | 7 | Review language. |

The first five belong to the listing tool and the last three to the reviews tool.

The list is served without an API key, so a client can read it before a user has signed up.

## Errors and failure paths

Plan for these rather than assuming a happy path.

**`salary.source` decides whether the figure is a fact or a model output.** `EMPLOYER_PROVIDED` came from the posting. `ESTIMATED` is Glassdoor's own estimate for the role and market, and mixing the two into one median produces a number that describes neither. Filter on `source` before you aggregate, and say which set a published figure came from.

**A single stated salary arrives as `min`, `median` and `max` all equal.** Three of the 30 postings in the sample looked like that. A range of zero is a point figure, not a missing range.

**`salary` can be absent, and `period` can be `HOURLY` rather than `ANNUAL`.** One posting in the sample carried no salary at all. Converting hourly to annual is your assumption to make, not something the response does.

**The listing `description` is a truncated snippet.** Eighteen of the 30 samples ended mid-sentence with an ellipsis. The full text is only on the detail tool, so a prompt that reads descriptions costs one call per posting.

**Pagination is token-based, and `otherPages` holds tokens rather than page URLs.** `pagination.otherPages` maps a page number to an opaque base64 token, and that token is what goes into `nextPageToken`. Keep the other parameters unchanged while paging.

**`www.glassdoor.com` is the default and is not a value you can pass.** The `domain` enum lists the 22 regional sites, so the US site is what you get when you leave `domain` off. There is nothing to send for it.

**`expired` is on the detail tool only.** A listing page can still show a posting the employer has closed, and only the detail call reports it. Check the flag before you act on an old `ageInDays`.

**A salary figure and an employer rating are Glassdoor's numbers.** They come from Glassdoor's own data and models, so attribute them rather than presenting them as market truth.

**An employer id that matches no company still answers as a success.** The reviews tool returns `requestMetadata.status` set to `ok`, an `employer` object with `reviewsCount` at 0 and no `name`, and an empty `reviews` array. `employer.name` and `logoUrl` are read from the returned reviews, so they are also missing on any page where the filters match nothing. Test the length of `reviews` before reading its first element.

**The review total moves with the filters.** `searchInformation.totalResults` counts matching reviews and leaves out contract, intern and freelance ones by default, so it usually reads lower than `employer.reviewsCount`. Quote `reviewsCount` for the size of the company's review base and `totalResults` for the depth of the set you are paging.

**Seven fields on a review are optional.** `jobTitle`, `location`, `employmentStatus`, `adviceToManagement`, `recommendToFriend`, `ceoApproval` and `businessOutlook` arrive on some reviews and not on others. In a page of 100 reviews `adviceToManagement` was present on 21, `ceoApproval` on 58, `recommendToFriend` on 61 and `location` on 90. Test for the key before reading it, and count an absent `recommendToFriend` as no answer, not as a no.

Results that carry data also carry a `requestMetadata.id` worth quoting in support.

## Pricing, free tier and limits

Each Glassdoor tool costs **10 credits per successful call**. Response size does not change the price, so a 30-posting page costs the same as a single detail call, which makes the listing tool the cheap way to cover a market and the detail tool the expensive way. A reviews call costs the same 10 credits for 10 reviews or for 100, so set `num` to what the question needs.

The free tier is **1,000 credits every month with no card**, which is 100 Glassdoor calls at the base rate. It renews with the billing cycle, so a low-volume agent runs on the free tier indefinitely.

Paid plans start at **$59 a month** for 200,000 credits, which is 20,000 calls. The unit price falls with volume, from **$2.95 per 1,000 calls** on the entry plan to **$1.19** on Basic and **$0.83** across the Growth tiers. Current figures live on the [pricing page](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp).

Your plan also sets concurrency. The free tier allows 5 requests at a time, Startup 5, Basic 15, and the Growth tiers run from 50 to 500. Retry on the 429 with a backoff in anything unattended, because an agent that walks a page of postings will reach the ceiling before you do.

A request that comes back non-200 is not billed. A successful call that finds nothing is still a call.

A note on cost per answer. Thirty postings arrive for 10 credits, and reading all thirty in full costs 300 more. Most comp and hiring questions are answerable from the listing alone, so reach for the detail tool per posting rather than per page.

## Tool selection

Start from what the prompt gives you. A role and a place go to the listing tool, and a Glassdoor posting URL goes straight to the detail tool. A company goes to the reviews tool, by the employer id from its Glassdoor URL or from a posting's `employer.id`.

Then ask what the answer needs. Salary, employer rating, skills, location and age all arrive with the listing, which covers comp benchmarking, hiring-trend monitoring and sourcing shortlists in one call. The detail tool exists for the full description and the stated qualifications, which is what a matching or resume-tailoring pipeline needs and what a market summary does not.

The reviews tool answers a different question, what working at a company is like. Its `employer.ratings` block settles a rating comparison on its own, and the review text is there for the reasons behind a score. Narrow the set with `q`, `jobTitle`, `rating` or `currentEmployees` before raising `num`, because a filtered page is cheaper to read than a long one.

## How it compares

Glassdoor has no public jobs API, so the honest comparison is against a job board feed and against Glassdoor's own site.

| | A job board feed | Glassdoor on the site | This server |
| :--- | :--- | :--- | :--- |
| Eligibility | A partner agreement per board | A browser and a login prompt | An API key |
| Employer rating | Not included | Shown | On every posting |
| Salary provenance | Rarely stated | Shown | `source` on every figure |
| Skills tags | Board-dependent | Shown | An array per posting |
| Employee reviews | Not included | Shown | A tool of their own, with category ratings |
| Regional sites | Separate integrations | Separate sites | A parameter |
| Structured output | Feed-dependent | None | JSON |

The row that decides it is salary provenance. Comp work falls apart when an employer figure and a modelled estimate land in the same column, and this is the field that keeps them apart.

## FAQ

### Is there an official Glassdoor MCP server?

Glassdoor does not publish one, and it does not publish a public jobs API either. This one is maintained by HasData and reads public Glassdoor pages.

### What is a Glassdoor MCP server?

An MCP server exposes tools an AI client can call. This one turns Glassdoor job searches, postings and company reviews into JSON an agent can reason over, without a browser or a scraping library in your stack.

### Do I need a Glassdoor account?

No. The only credential is your HasData key.

### Are the salaries real or estimated?

Both, and the response says which. `salary.source` is `EMPLOYER_PROVIDED` for a figure the employer published and `ESTIMATED` for Glassdoor's own model. Read that field before you average anything.

### Does it return company reviews?

Yes. The reviews tool returns a company's employee reviews by employer id, each with pros, cons, an overall rating and six category ratings, next to the company's aggregate scores. The listing and detail tools carry only the aggregate `rating` Glassdoor shows beside a company name.

### Which countries are covered?

The US site by default, plus 22 regional ones from `www.glassdoor.co.uk` through `www.glassdoor.co.in`, `www.glassdoor.com.au` and the language-split Belgian, Canadian and Swiss sites. Pass `domain` to switch. The reviews tool has no `domain`. It reads a company's reviews by employer id and filters them by `language`, with seven to choose from.

### How do I page through results?

On the listing tool, take the token for the page you want from `pagination.otherPages` and send it as `nextPageToken`, leaving `keyword`, `location` and `sort` unchanged. On the reviews tool, send `page` with the number in `pagination.nextPage`.

### Can I use this together with other HasData APIs?

Yes. One key covers everything, and one endpoint serves them all through the `apis` parameter. Point a client at `?apis=glassdoor,indeed` to get both tool sets in one connection, or at [`mcp.hasdata.com/mcp`](https://docs.hasdata.com/mcp-server?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp) for the full catalogue.

### Is HasData affiliated with Glassdoor?

No. HasData is an independent service and is not affiliated with, endorsed by, or sponsored by Glassdoor. Glassdoor is a trademark of its respective owner. The tools work with publicly available data only, and you are responsible for using the results in line with Glassdoor's terms and the law that applies to you.

### Compliance and personal data

Job postings are business records, and the job tools return no candidate data. Reviews carry no author name or profile, only the job title, location and employment details shown with the review. Three things still need care. Employer ratings and salary estimates are Glassdoor's own aggregates, so republishing them without attribution misrepresents whose numbers they are. A posting at a very small employer can name a person as the contact. And a job title with a location at a small employer can point to one person, so treat stored review text as personal data and make sure you have a lawful basis for it under GDPR, CCPA or the equivalent rules in your jurisdiction.

## HasData links

- [Glassdoor Scraper API](https://hasdata.com/apis/glassdoor-api?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp), the REST endpoints behind these tools
- [API documentation](https://docs.hasdata.com/apis/glassdoor/listing?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)
- [MCP server documentation](https://docs.hasdata.com/mcp-server?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)
- [Pricing](https://hasdata.com/prices?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)
- [Dashboard](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=glassdoor-mcp)

Other HasData MCP servers: [Indeed](https://github.com/HasData/indeed-mcp), [Google Search](https://github.com/HasData/google-search-mcp), [Google Maps](https://github.com/HasData/google-maps-mcp), [Google Trends](https://github.com/HasData/google-trends-mcp), [Google Flights](https://github.com/HasData/google-flights-mcp), [DuckDuckGo](https://github.com/HasData/duckduckgo-mcp), [YouTube](https://github.com/HasData/youtube-mcp), [TikTok](https://github.com/HasData/tiktok-mcp), [Instagram](https://github.com/HasData/instagram-mcp), [Amazon](https://github.com/HasData/amazon-mcp), [Walmart](https://github.com/HasData/walmart-mcp), [Shopify](https://github.com/HasData/shopify-mcp), [Yelp](https://github.com/HasData/yelp-mcp), [Zillow](https://github.com/HasData/zillow-mcp), [Redfin](https://github.com/HasData/redfin-mcp), [Airbnb](https://github.com/HasData/airbnb-mcp), [Booking.com](https://github.com/HasData/booking-mcp).

## Development

The launcher is a thin stdio bridge to the remote server, so there is nothing to build.

```bash
npm install
HASDATA_API_KEY=your_key_here npm test
```

The tests in `test/` assert the tool contract, the part that can break without a commit here. They check that `?apis=glassdoor` returns the expected tool count, that no name changed, that every tool still declares its required parameters and carries a description, that `sort` still offers both orders, and that the key in use is actually accepted. That last check calls a tool for real and costs 10 credits, which is the price of a canary that can fail for the right reason.

One test asserts that a live posting still carries `salary.source`. The README leans on that field to keep employer figures apart from estimates, and a response that quietly dropped it would leave the advice standing with nothing behind it. Another asserts that the posting still carries `employer.id`, the number the reviews tool takes as `employerId`, and that the reviews tool still offers the five review orders named above. It rides on the same paid call.

The contract suite also runs weekly on a schedule, because the upstream tool list can change without anyone touching this repository.

## Contributing

A tool table, a response sample or a documented behaviour that does not match reality is worth an issue. There is a template for exactly that. Pull requests are welcome for the same, and for anything in the launcher.

## License

MIT, see [LICENSE](LICENSE).
