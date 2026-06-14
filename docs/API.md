# TikTok Affiliate Bot API Documentation

## Base URL
```
http://localhost:3000/api
```

## Content Creator API

### Create Content
**POST** `/content/create`

Request:
```json
{
  "title": "Amazing Product Review",
  "description": "Check out this awesome product!",
  "affiliateLinks": [
    {
      "product": "Product Name",
      "link": "https://amzn.to/xxx",
      "network": "amazon"
    }
  ]
}
```

### Schedule Content
**POST** `/content/schedule`

Request:
```json
{
  "videoId": "uuid",
  "scheduledTime": "2024-01-15T14:30:00Z"
}
```

### Get Scheduled Content
**GET** `/content/scheduled`

## Conversion Tracker API

### Get Conversion Statistics
**GET** `/conversions/stats`

### Get Stats by Video
**GET** `/conversions/by-video/:videoId`

### Get Stats by Product
**GET** `/conversions/by-product`

## Trend Analyzer API

### Get Current Trends
**GET** `/trends/current`

### Get Product Recommendations
**GET** `/trends/recommendations`

### Get Optimal Posting Times
**GET** `/trends/optimal-times`

## Comment Automation API

### Get Pending Comments
**GET** `/comments/pending`

### Respond to Comment
**POST** `/comments/respond`

### Get Response Statistics
**GET** `/comments/stats`
