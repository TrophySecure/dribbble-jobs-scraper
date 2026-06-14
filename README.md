[Dribbble Jobs Scraper](https://apify.com/shahidirfan/dribbble-jobs-scraper?fpr=data)

Extract comprehensive design job listings from Dribbble.com with ease. Collect job titles, company details, locations, and complete job descriptions at scale. Perfect for recruiters, job seekers, and market researchers tracking opportunities in the creative industry.

## Features

- **Complete Job Data** — Extract titles, companies, locations, and full job descriptions
- **Automated Pagination** — Navigate through multiple pages to collect all available listings
- **Customizable Collection** — Set exact number of jobs to collect with precise limits
- **Company Information** — Capture company websites, logos, and contact details
- **Clean Structured Output** — Well-formatted data ready for analysis and integration

## Use Cases

### Recruitment & Talent Acquisition

Identify companies actively hiring designers and creative professionals. Build comprehensive databases of potential clients and track competitors' hiring patterns across the design industry.

### Job Market Intelligence

Track demand for specific design roles like UI/UX, Product Design, Graphic Design, or Animation. Analyze which locations and companies are most active in the creative job market.

### Career Research & Planning

Monitor job postings from target companies and analyze the skills and experience requirements they seek. Understand salary ranges and job types in the design industry.

### Job Board Aggregation

Collect design-specific jobs from Dribbble to power niche job boards, notification services, or recruitment platforms focused on creative talent.

### Market Analysis & Reporting

Build datasets for business intelligence on the design job market. Track trends in remote work, location preferences, and emerging design specializations.

---

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `startUrl` | String | No | — | Start scraping from a specific Dribbble jobs URL |
| `collectDetails` | Boolean | No | `true` | Extract full job descriptions from detail pages |
| `results_wanted` | Integer | No | `20` | Maximum number of jobs to collect |
| `max_pages` | Integer | No | `10` | Safety cap on pages to visit |
| `proxyConfiguration` | Object | No | Residential proxies | Proxy settings for reliable scraping |

---

## Output Data

Each item in the dataset contains:

| Field | Type | Description |
| --- | --- | --- |
| `title` | String | Job position title |
| `company` | String | Hiring company name |
| `location` | String | Work location or remote status |
| `job_type` | String | Employment type (Full-time, Contract, etc.) |
| `date_posted` | String | When the job was posted |
| `description_html` | String | Full job description with HTML formatting |
| `description_text` | String | Clean text version of job description |
| `company_website` | String | Company website URL |
| `url` | String | Direct link to job posting |
| `image_url` | String | Company logo URL |

---

## Usage Examples

### Basic Job Collection

Extract the latest 50 design jobs from Dribbble:

```
{
    "results_wanted": 50
}
```

### Complete Job Details

Collect jobs with full descriptions and company information:

```
{
    "collectDetails": true,
    "results_wanted": 100,
    "max_pages": 15
}
```

### High-Reliability Extraction

Use residential proxies for maximum reliability:

```
{
    "results_wanted": 200,
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": ["RESIDENTIAL"]
    }
}
```

### Custom Start URL

Scrape from a specific Dribbble jobs category:

```
{
    "startUrl": "https://dribbble.com/jobs?category=product-design",
    "results_wanted": 75
}
```

---

## Sample Output

```
{
    "title": "Senior Product Designer",
    "company": "Design Studio Co",
    "location": "San Francisco, CA",
    "job_type": "Full-time",
    "date_posted": "2 weeks ago",
    "description_html": "<p>We are looking for a Senior Product Designer to join our growing team...</p><p><strong>Requirements:</strong></p><ul><li>5+ years of product design experience</li><li>Proficiency in Figma and Sketch</li><li>Experience with user research</li></ul>",
    "description_text": "We are looking for a Senior Product Designer to join our growing team... Requirements: 5+ years of product design experience Proficiency in Figma and Sketch Experience with user research",
    "company_website": "https://designstudio.co",
    "url": "https://dribbble.com/jobs/12345-Senior-Product-Designer",
    "image_url": "https://cdn.dribbble.com/userupload/logo.png"
}
```

---

## Tips for Best Results

### Choose Working URLs

- Verify Dribbble URLs are accessible before running
- Start with popular job categories for better results
- Test with different job types and locations

### Optimize Collection Size

- Start small (20-50 jobs) for testing data quality
- Increase gradually for production runs
- Balance speed versus comprehensive data needs

### Proxy Configuration

For reliable results, residential proxies are recommended:

```
{
    "proxyConfiguration": {
        "useApifyProxy": true,
        "apifyProxyGroups": ["RESIDENTIAL"]
    }
}
```

### Respect Rate Limits

- Allow reasonable delays between requests
- Use proxy rotation for large-scale extraction
- Schedule runs during off-peak hours when possible

---

## Integrations

Connect your design job data with:

- **Google Sheets** — Export for analysis and job tracking
- **Airtable** — Build searchable design job databases
- **Slack** — Get notifications for new design opportunities
- **Make** — Create automated job alert workflows
- **Zapier** — Trigger actions when jobs match criteria
- **Webhooks** — Send data to custom applications

### Export Formats

Download data in multiple formats:

- **JSON** — For developers and API integrations
- **CSV** — For spreadsheet analysis and reporting
- **Excel** — For business presentations and offline use
- **XML** — For system integrations and feeds

---

## Frequently Asked Questions

### How many jobs can I collect?

You can collect up to thousands of jobs. The practical limit depends on Dribbble's available listings and your proxy configuration.

### Does it extract full job descriptions?

Yes, when `collectDetails` is enabled, the scraper visits each job's detail page to extract complete descriptions, requirements, and company information.

### Can I scrape specific job categories?

Yes, use the `startUrl` parameter to target specific Dribbble job categories like product design, UI/UX, or graphic design.

### What if some data is missing?

Some fields may be empty if the job posting doesn't include that information. The scraper handles missing data gracefully.

### How often should I run the scraper?

You can run it as frequently as needed. Many users schedule daily or weekly runs to track new design job opportunities.

### Does it handle remote jobs?

Yes, the scraper captures location information including remote work status and hybrid arrangements.

### Can I filter by location or job type?

The scraper collects all available jobs. You can filter the results after collection using the extracted location and job_type fields.

### What makes this scraper reliable?

It uses residential proxies, handles anti-bot measures, and includes retry logic for failed requests.

---

## Support

For issues or feature requests, contact support through the Apify Console.

### Resources

- [Apify Documentation](https://docs.apify.com/)
- [API Reference](https://docs.apify.com/api/v2)
- [Scheduling Runs](https://docs.apify.com/schedules)

---

## Legal Notice

This actor is designed for legitimate data collection purposes. Users are responsible for ensuring compliance with website terms of service and applicable laws. Use data responsibly and respect rate limits.