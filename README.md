# Vehicle Management System

Infrastructure-as-Code approach to managing vehicle fleet, maintenance, insurance, and expenses.

## Overview

This repository provides a structured, version-controlled system for tracking all aspects of vehicle ownership including maintenance history, upgrades, insurance policies, budgets, and research.

## Directory Structure

```
vehicle-management/
├── vehicles/           # Vehicle definitions and specifications
├── maintenance/        # Maintenance records and schedules
│   ├── logs/          # Historical maintenance logs
│   └── schedules/     # Scheduled maintenance plans
├── insurance/         # Insurance documentation
│   ├── policies/      # Active and historical policies
│   └── claims/        # Claim records
├── upgrades/          # Vehicle modifications and upgrades
│   ├── completed/     # Completed upgrade records
│   └── planned/       # Planned upgrades with research
├── budget/            # Financial tracking
├── research/          # Research and documentation
│   ├── parts/         # Parts research and comparisons
│   ├── services/      # Service provider research
│   └── upgrades/      # Upgrade research and planning
├── templates/         # YAML templates for records
└── scripts/           # Automation scripts
```

## Getting Started

### 1. Initialize Git Repository

```bash
cd vehicle-management
git init
git add .
git commit -m "Initial commit: Vehicle management system"
```

### 2. Add Your Vehicles

Create a vehicle definition file in `vehicles/` using the template:

```bash
cp templates/vehicle-template.yml vehicles/my-car.yml
# Edit with your vehicle details
```

### 3. Track Maintenance

Log maintenance using the template:

```bash
cp templates/maintenance-log.yml maintenance/logs/$(date +%Y-%m-%d)-oil-change.yml
# Edit with maintenance details
```

## File Naming Conventions

- **Vehicles**: `<year>-<make>-<model>.yml` (e.g., `2020-toyota-camry.yml`)
- **Maintenance Logs**: `YYYY-MM-DD-<description>.yml` (e.g., `2024-03-15-oil-change.yml`)
- **Insurance Policies**: `<vehicle>-policy-YYYY.yml` (e.g., `camry-policy-2024.yml`)
- **Upgrades**: `YYYY-MM-DD-<vehicle>-<upgrade>.yml`
- **Research**: `<topic>-<date>.md` or `<topic>.yml`

## Data Format

All structured data uses YAML format for:
- Human readability
- Git-friendly diffs
- Easy parsing and automation
- Consistency with Infrastructure-as-Code practices

## Automation Scripts

### Generate Summary Report
```bash
./scripts/summary.sh
```

### Export to Spreadsheet
```bash
python3 scripts/generate-report.py --format xlsx --output vehicle-report.xlsx
```

## Best Practices

1. **Commit Regularly**: Commit after each maintenance, upgrade, or significant change
2. **Use Descriptive Messages**: `git commit -m "Maintenance: 2020 Camry oil change at 45,000 miles"`
3. **Tag Milestones**: `git tag -a v1.0-50k-miles -m "Reached 50,000 miles"`
4. **Branch for Planning**: Use branches for researching major decisions
5. **Keep Receipts**: Store PDF receipts in appropriately named files

## Backup Strategy

- **Git Remote**: Push to private GitHub/GitLab repository
- **Local Backups**: Regular git bundle backups
- **Documents**: Encrypt sensitive documents (insurance cards, registration)

## Security Considerations

⚠️ **Before pushing to remote repository:**
- Review `.gitignore` for sensitive data
- Redact VINs, policy numbers, and personal info if sharing publicly
- Consider using git-crypt for sensitive files

## Maintenance Tracking

Track both scheduled and completed maintenance:

- **Scheduled**: Use `maintenance/schedules/` for upcoming maintenance
- **Completed**: Log in `maintenance/logs/` with dates and costs
- **Recurring**: Use consistent naming for easy searching (e.g., oil-change, tire-rotation)

## Budget Tracking

Monitor expenses in `budget/spending-log.yml`:
- Categorize expenses (maintenance, fuel, insurance, upgrades)
- Track against budget limits
- Generate monthly/annual summaries

## Contributing

This is a personal repository, but the structure can be forked and adapted for your own use.

## License

Personal use - adapt as needed for your vehicle management needs.
