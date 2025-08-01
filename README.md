# ====================
# README.md
# ====================

# Commission Calculator Sinatra App

A web application for calculating various types of sales commissions.

## Features

- Single sale commissions
- Period-based commissions  
- Tiered commission structures
- Shared commissions between agents and team leads
- RESTful API endpoints
- Web interface for calculations
- Comprehensive test suite

## Installation

```bash
bundle install
```

## Running the Application

```bash
# Development
bundle exec rerun ruby app.rb

# Production
bundle exec rackup
```

## Running Tests

```bash
bundle exec rspec
```

## API Endpoints

### POST /api/single_sale
Calculate commission for a single sale.

```json
{
  "sale_amount": 10000,
  "commission_rate": 0.05
}
```

### POST /api/shared
Calculate shared commission between agent and team lead.

```json
{
  "sale_amount": 10000,
  "agent_rate": 0.05,
  "sharing_scheme": "override",
  "scheme_params": {
    "override_rate": 0.1
  }
}
```

## Commission Types Supported

1. **Single Sale** - Commission per individual sale
2. **Period Commission** - Commission on total period sales
3. **Tiered Commission** - Different rates for different sales brackets
4. **Shared Commission** - Split between agent and team lead
   - Percentage Split
   - Override System
   - Hybrid Models

## Testing

The application includes comprehensive tests covering:
- All commission calculation methods
- API endpoints
- Error handling
- Edge cases

Run tests with: `bundle exec rspec`