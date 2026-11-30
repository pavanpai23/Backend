# AWS API HTTP Example

A minimal Serverless Framework HTTP API deployed on AWS Lambda and API
Gateway. The service exposes a public `GET /` endpoint that returns a JSON
health-style response.

## Technology

- Serverless Framework v4
- AWS Lambda
- Amazon API Gateway HTTP API
- Node.js 24
- ARM64 architecture

## Project structure

```text
aws-api-http/
├── handler.js       # Lambda function implementation
├── serverless.yml   # AWS service and HTTP endpoint configuration
└── README.md
```

## Prerequisites

- A supported Node.js installation
- Serverless Framework v4
- An AWS account
- AWS credentials with permission to create Lambda and API Gateway resources

Install the Serverless CLI:

```bash
npm install --global serverless
```

Configure AWS credentials using one of the methods supported by the AWS CLI
or Serverless Framework:

```bash
aws configure
```

## Deployment

Run the deployment from this directory:

```bash
serverless deploy
```

The AWS region, stage, and account used by the deployment depend on your AWS
profile and Serverless configuration. Copy the generated `GET` endpoint from
the CLI output after deployment.

## Invoke the API

Replace the URL below with the endpoint printed by `serverless deploy`:

```bash
curl https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/
```

Expected response:

```json
{
  "message": "Go Serverless v4! Your function executed successfully!"
}
```

The endpoint is public by default because no authentication or authorizer is
configured in `serverless.yml`.

## Local development

Serverless Dev Mode connects local code to the deployed function:

```bash
serverless dev
```

Press `Ctrl+C` when finished. Run `serverless deploy` again to publish local
code changes permanently.

## Remove the deployment

Delete the AWS resources created for this service:

```bash
serverless remove
```
