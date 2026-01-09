# Inventory Custodian Agent - EvoClinic LIMS

## Overview

The Inventory Custodian Agent manages laboratory inventory through predictive demand forecasting, automated purchase order generation, and intelligent batching recommendations. It prevents stockouts while minimizing excess inventory.

**Agent Type**: Supply Chain & Inventory Management

**Primary Responsibilities**:
- Demand forecasting for reagents and supplies
- Automated purchase order generation
- Inventory level optimization
- Supplier management
- Cost optimization

**Requirements**: 10.1-10.4

## Architecture

### Core Components

1. **Demand Forecasting Engine**: Predicts future demand
2. **PO Generation Engine**: Creates purchase orders
3. **Inventory Optimizer**: Optimizes stock levels
4. **Supplier Manager**: Manages supplier relationships
5. **Cost Analyzer**: Analyzes and optimizes costs

### Inventory Management Pipeline

```
1. Monitor Current Inventory
   ↓
2. Analyze Historical Usage
   ↓
3. Forecast Future Demand
   ↓
4. Calculate Reorder Points
   ↓
5. Generate Purchase Orders
   ↓
6. Optimize Batching
   ↓
7. Submit to Suppliers
   ↓
8. Track Delivery
```

## Demand Forecasting Model

### Forecasting Algorithm

The Inventory Custodian uses a hybrid forecasting approach combining multiple models:

```
Forecast = (w1 × Time Series) + (w2 × Seasonal) + (w3 × Trend) + (w4 × External)

Where:
- Time Series: ARIMA model based on historical usage
- Seasonal: Seasonal decomposition (weekly, monthly patterns)
- Trend: Linear trend analysis
- External: External factors (holidays, events, campaigns)

Weights:
- w1 = 0.40 (Time series importance)
- w2 = 0.30 (Seasonal importance)
- w3 = 0.20 (Trend importance)
- w4 = 0.10 (External factors importance)
```

### Forecasting Inputs

```json
{
  "item_id": "ITEM001",
  "item_name": "Glucose Reagent",
  "historical_usage": [
    {
      "date": "2024-01-01",
      "quantity": 50,
      "unit": "mL"
    },
    {
      "date": "2024-01-02",
      "quantity": 55,
      "unit": "mL"
    }
  ],
  "seasonal_factors": {
    "monday": 1.2,
    "tuesday": 1.1,
    "wednesday": 1.0,
    "thursday": 1.0,
    "friday": 0.9,
    "saturday": 0.5,
    "sunday": 0.3
  },
  "trend": 0.05,
  "external_factors": [
    {
      "date": "2024-01-15",
      "factor": "holiday",
      "impact": -0.3
    }
  ]
}
```

### Forecast Output

```json
{
  "forecast_id": "FOR001",
  "item_id": "ITEM001",
  "item_name": "Glucose Reagent",
  "forecast_date": "2024-01-08",
  "forecast_period": "2024-01-09 to 2024-01-15",
  "forecasts": [
    {
      "date": "2024-01-09",
      "forecast_quantity": 52,
      "confidence_interval_low": 45,
      "confidence_interval_high": 59,
      "confidence_level": 0.95
    },
    {
      "date": "2024-01-10",
      "forecast_quantity": 54,
      "confidence_interval_low": 46,
      "confidence_interval_high": 62,
      "confidence_level": 0.95
    }
  ],
  "total_forecast": 365,
  "forecast_accuracy": 0.92
}
```

## Purchase Order Generation

### Reorder Point Calculation

```
Reorder Point = (Average Daily Usage × Lead Time) + Safety Stock

Where:
- Average Daily Usage: Average daily consumption
- Lead Time: Days from order to delivery
- Safety Stock: Buffer for demand variability

Safety Stock = Z-score × Standard Deviation × √Lead Time

Where:
- Z-score: 1.65 for 95% service level
- Standard Deviation: Variability in daily usage
```

### PO Generation Logic

```
IF Current Inventory < Reorder Point:
  THEN
    Order Quantity = (Max Inventory - Current Inventory)
    Create Purchase Order
    Submit to Supplier
    Log PO Creation
```

### Purchase Order Structure

```json
{
  "po_id": "PO001",
  "po_number": "PO-2024-001",
  "po_date": "2024-01-08",
  "supplier_id": "SUP001",
  "supplier_name": "Reagent Supplier Inc.",
  "facility_id": "FAC001",
  "facility_name": "Springfield Lab",
  "items": [
    {
      "item_id": "ITEM001",
      "item_name": "Glucose Reagent",
      "quantity": 100,
      "unit": "mL",
      "unit_price": 50.00,
      "total_price": 5000.00,
      "reorder_point": 30,
      "current_inventory": 25,
      "lead_time_days": 3,
      "safety_stock": 20
    },
    {
      "item_id": "ITEM002",
      "item_name": "Sodium Reagent",
      "quantity": 50,
      "unit": "mL",
      "unit_price": 75.00,
      "total_price": 3750.00,
      "reorder_point": 20,
      "current_inventory": 15,
      "lead_time_days": 3,
      "safety_stock": 15
    }
  ],
  "total_amount": 8750.00,
  "delivery_date": "2024-01-11",
  "status": "submitted",
  "notes": "Routine reagent replenishment"
}
```

### Automated PO Submission

```json
{
  "po_submission": {
    "enabled": true,
    "submission_method": "api|email|edi",
    "submission_schedule": "real-time|daily|weekly",
    "batch_size": 1,
    "auto_approval": true,
    "approval_threshold": 10000,
    "notification": true
  }
}
```

## Batching Recommendations

### Batching Strategy

The Inventory Custodian recommends optimal batching to minimize costs while maintaining service levels:

```
Batch Cost = (Order Cost × Number of Orders) + (Holding Cost × Average Inventory)

Where:
- Order Cost: Cost per purchase order
- Number of Orders: Annual orders
- Holding Cost: Cost to hold inventory per unit per year
- Average Inventory: Average inventory level

Economic Order Quantity (EOQ) = √(2 × Annual Demand × Order Cost / Holding Cost)
```

### Batching Recommendation

```json
{
  "batching_recommendation": {
    "item_id": "ITEM001",
    "item_name": "Glucose Reagent",
    "current_batch_size": 50,
    "recommended_batch_size": 75,
    "annual_demand": 5000,
    "order_cost": 100,
    "holding_cost": 10,
    "economic_order_quantity": 70,
    "current_annual_cost": 12500,
    "recommended_annual_cost": 11200,
    "annual_savings": 1300,
    "recommendation": "Increase batch size to 75 units to reduce costs"
  }
}
```

## Supplier Management

### Supplier Configuration

```json
{
  "supplier_id": "SUP001",
  "supplier_name": "Reagent Supplier Inc.",
  "contact_person": "John Smith",
  "contact_email": "john@supplier.com",
  "contact_phone": "+1-555-0123",
  "address": "123 Supplier St, City, State 12345",
  "payment_terms": "Net 30",
  "lead_time_days": 3,
  "minimum_order_value": 500,
  "discount_tiers": [
    {
      "quantity_min": 0,
      "quantity_max": 100,
      "discount_percent": 0
    },
    {
      "quantity_min": 101,
      "quantity_max": 500,
      "discount_percent": 5
    },
    {
      "quantity_min": 501,
      "quantity_max": 1000,
      "discount_percent": 10
    }
  ],
  "performance_metrics": {
    "on_time_delivery_rate": 0.98,
    "quality_acceptance_rate": 0.99,
    "response_time_hours": 2
  }
}
```

### Supplier Performance Tracking

```json
{
  "supplier_performance": {
    "supplier_id": "SUP001",
    "evaluation_period": "2024-01-01 to 2024-01-31",
    "metrics": {
      "on_time_delivery_rate": 0.98,
      "quality_acceptance_rate": 0.99,
      "response_time_hours": 2,
      "price_competitiveness": 0.95,
      "communication_quality": 0.97
    },
    "overall_score": 0.97,
    "rating": "excellent",
    "recommendation": "Continue partnership"
  }
}
```

## Inventory Optimization

### Inventory Levels

```json
{
  "inventory_optimization": {
    "item_id": "ITEM001",
    "item_name": "Glucose Reagent",
    "current_inventory": 25,
    "reorder_point": 30,
    "safety_stock": 20,
    "maximum_inventory": 150,
    "economic_order_quantity": 70,
    "status": "below_reorder_point",
    "recommendation": "Place purchase order immediately"
  }
}
```

### Inventory Alerts

```json
{
  "alert_id": "ALT001",
  "alert_type": "inventory",
  "severity": "high",
  "item_id": "ITEM001",
  "item_name": "Glucose Reagent",
  "current_inventory": 25,
  "reorder_point": 30,
  "alert_time": "2024-01-08T10:30:00Z",
  "recommendation": "Place purchase order for 75 units",
  "estimated_stockout_date": "2024-01-10",
  "notification_status": "sent"
}
```

## Cost Optimization

### Cost Analysis

```json
{
  "cost_analysis": {
    "item_id": "ITEM001",
    "item_name": "Glucose Reagent",
    "analysis_period": "2024-01-01 to 2024-01-31",
    "metrics": {
      "total_cost": 5000,
      "unit_cost": 50,
      "order_cost": 100,
      "holding_cost": 500,
      "total_units_purchased": 100,
      "total_units_used": 95,
      "waste_percentage": 5
    },
    "optimization_opportunities": [
      {
        "opportunity": "Increase batch size",
        "potential_savings": 300,
        "implementation_effort": "low"
      },
      {
        "opportunity": "Negotiate volume discount",
        "potential_savings": 500,
        "implementation_effort": "medium"
      }
    ]
  }
}
```

## Monitoring and Metrics

### Inventory Metrics

1. **Inventory Turnover**: Number of times inventory is sold/used per year
2. **Days Inventory Outstanding**: Average days inventory is held
3. **Stockout Rate**: Percentage of time item is out of stock
4. **Inventory Accuracy**: Percentage of physical inventory matching system
5. **Carrying Cost**: Cost to hold inventory per unit per year

### Performance Thresholds

- **Stockout Alert**: If stockout rate exceeds 1%
- **Inventory Accuracy Alert**: If accuracy falls below 95%
- **Carrying Cost Alert**: If carrying cost exceeds budget by 10%
- **Supplier Performance Alert**: If supplier score falls below 0.90

## Configuration

### Forecasting Configuration

```json
{
  "forecasting": {
    "algorithm": "hybrid",
    "weights": {
      "time_series": 0.40,
      "seasonal": 0.30,
      "trend": 0.20,
      "external": 0.10
    },
    "forecast_period_days": 30,
    "confidence_level": 0.95,
    "update_frequency": "daily"
  }
}
```

### PO Generation Configuration

```json
{
  "po_generation": {
    "enabled": true,
    "auto_submission": true,
    "submission_method": "api",
    "submission_schedule": "real-time",
    "batch_size": 1,
    "approval_threshold": 10000,
    "notification": true
  }
}
```

### Inventory Optimization Configuration

```json
{
  "inventory_optimization": {
    "service_level": 0.95,
    "safety_stock_multiplier": 1.65,
    "reorder_point_calculation": "demand_based",
    "maximum_inventory_multiplier": 3.0,
    "review_frequency": "daily"
  }
}
```

## Integration Points

### External Systems

1. **Supplier Systems**: PO submission and tracking
2. **Accounting System**: Cost tracking and analysis
3. **Warehouse Management**: Inventory tracking
4. **Laboratory Information System**: Usage data
5. **Notification System**: Alerts and notifications

### API Endpoints

- `GET /api/inventory/items`: List inventory items
- `GET /api/inventory/items/{item_id}`: Get item details
- `POST /api/inventory/forecast`: Generate forecast
- `POST /api/inventory/purchase-orders`: Create PO
- `GET /api/inventory/purchase-orders`: List POs
- `GET /api/inventory/suppliers`: List suppliers
- `GET /api/inventory/metrics`: Get inventory metrics

## Compliance

Inventory Custodian Agent complies with:
- NABL requirements for reagent management
- NABH requirements for supply chain management
- HIPAA requirements for PHI protection
- Indian compliance standards (DPDP Act, IT Act)
- German compliance standards (GDPR, BDSG)
