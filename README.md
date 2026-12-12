# Lean Enterprise Consulting

Website for [lec.guru](https://lec.guru), built with Gatsby. Blog content is sourced from WordPress, and the contact form sends messages through AWS services.

## Requirements

- Node.js and npm. The Node.js version used by the project is specified in `.nvmrc` (`v18.14.2`).
- Access to the WordPress instance and its GraphQL API to develop and build the website.
- For deployment: AWS CLI installed and credentials with permissions to delete and upload objects to the S3 bucket, apply the `public-read` ACL, and create CloudFront invalidations.

## Installation and Development

From the project root directory:

1. Select the Node.js version specified by the project. For example, using [nvm](https://github.com/nvm-sh/nvm):

   ```sh
   nvm install
   nvm use
   ```

2. Install dependencies:

   ```sh
   npm ci
   ```

3. Configure `.env.development` and `.env.production` with the variables described below. These files are excluded from Git; contact an administrator to obtain the appropriate values.

4. Start the development server:

   ```sh
   npm run develop
   ```

   Open [http://localhost:8000](http://localhost:8000).

To build and preview the website locally:

```sh
npm run build
npm run serve
```

The build process fetches content from WordPress, so its GraphQL endpoint must be available.

## Environment Variables

Gatsby loads `.env.development` during development and `.env.production` when generating a production build. Define the following variables with the appropriate values for each environment:

| Variable                     | Description                                                                                                                                                                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GATSBY_AWS_BUCKET_NAME`     | Name of the S3 bucket where the website is published. The deployment script reads this value from `.env.development`.                                                                                                                                 |
| `GATSBY_AWS_CLOUDFRONT_ID`   | ID of the CloudFront distribution whose cache is invalidated after deployment. The deployment script reads this value from `.env.development`.                                                                                                        |
| `GATSBY_AWS_API_GATEWAY`     | API Gateway endpoint URL to which the contact form sends a POST request. The production endpoint is `https://691gzkm6n5.execute-api.us-east-1.amazonaws.com/production`.                                                                              |
| `GATSBY_GOOGLE_MAPS_API_KEY` | Google Maps API key used to display the website map.                                                                                                                                                                                                  |
| `WPGRAPHQL_URL`              | Variable present in the environment files for the WordPress GraphQL URL. **Currently unused**: `gatsby-config.js` directly defines the URL `https://www.blog.lec.guru/graphql`. Changing this variable alone will not change the blog content source. |

Example structure for each environment file. Replace the placeholders with the appropriate environment-specific values:

```dotenv
GATSBY_AWS_BUCKET_NAME=<bucket-name>
GATSBY_AWS_CLOUDFRONT_ID=<distribution-id>
GATSBY_AWS_API_GATEWAY=<endpoint-url>
GATSBY_GOOGLE_MAPS_API_KEY=<google-maps-api-key>
WPGRAPHQL_URL=<wordpress-graphql-url>
```

Variables prefixed with `GATSBY_` may be exposed in the generated browser-side code. Never store passwords or AWS secret keys in these variables. Restrict the Google Maps API key as appropriate.

## WordPress Blog

The blog runs on a WordPress instance hosted on AWS Lightsail. Its administration panel is available at [WordPress Admin](https://www.blog.lec.guru/wp-login.php).

Gatsby retrieves blog content from:

`https://www.blog.lec.guru/graphql`

The following WordPress plugins must be installed and activated:

- [WP Gatsby](https://github.com/gatsbyjs/wp-gatsby)
- [WPGraphQL](https://github.com/wp-graphql/wp-graphql)

## AWS Services and Contact Form

The website relies on the following AWS services:

- **S3:** Two buckets are used: one for the `lec.guru` website and another for redirecting `www.lec.guru`.
- **CloudFront:** Distributes the website and maintains a cache that is invalidated after deployment.
- **Route 53:** Manages the domain's hosted zone.
- **Lightsail:** Hosts the WordPress blog instance.
- **API Gateway, Lambda, and SES:** The contact form sends its data to [API Gateway](https://691gzkm6n5.execute-api.us-east-1.amazonaws.com/production). API Gateway invokes a Lambda function, which uses Amazon SES to send email messages.

## AWS Access

The following files contain AWS credentials:

- `lec_admin_credentials.csv`: Credentials for accessing the AWS Management Console.
- `lec_admin_accessKeys.csv`: Programmatic access credentials for interacting with AWS resources.

Request `lec_admin_accessKeys.csv` from the administrator through a secure channel before configuring programmatic access. Keep both files outside the repository. Never share or upload these credentials.

The Access Key ID and Secret Access Key in the CSV belong to an existing IAM user in AWS. There is no need to create new credentials or upload the CSV file to the AWS Console. The credentials must be configured locally through AWS CLI.

If the CSV file is unavailable or the access key is no longer active, request valid credentials from the administrator. AWS does not allow you to retrieve the Secret Access Key of an existing access key after its initial
