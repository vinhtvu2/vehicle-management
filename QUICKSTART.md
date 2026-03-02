# Quick Start Guide

Get your vehicle management system up and running in 5 minutes.

## Step 1: Initialize Git Repository

```bash
cd vehicle-management
git init
git add .
git commit -m "Initial commit: Vehicle management system"
```

## Step 2: Add Your First Vehicle

```bash
# Copy the template
cp templates/vehicle-template.yml vehicles/2020-toyota-camry.yml

# Edit the file with your vehicle details
nano vehicles/2020-toyota-camry.yml
# or use your preferred editor: vim, code, etc.
```

**Required edits:**
- Update year, make, model, trim
- Set purchase information
- Update current mileage
- Redact VIN and license plate (or remove if keeping private)

## Step 3: Log Your First Maintenance

```bash
# Copy the template with today's date
cp templates/maintenance-log.yml maintenance/logs/$(date +%Y-%m-%d)-oil-change.yml

# Edit the file
nano maintenance/logs/$(date +%Y-%m-%d)-oil-change.yml
```

**Fill in:**
- Date and mileage
- Service performed
- Costs
- Service provider

## Step 4: Set Up Your Budget

```bash
# Copy the budget plan
cp templates/budget-plan-2024.yml budget/budget-plan-2024.yml

# Edit with your actual numbers
nano budget/budget-plan-2024.yml
```

## Step 5: Generate Your First Report

```bash
# Run the summary script
./scripts/summary.sh

# Generate detailed report
python3 scripts/generate-report.py --format text
```

## Daily Workflow

### After Each Fuel Fill-Up
Add to `budget/spending-log-2024.yml`:
```yaml
- id: X
  date: 2024-03-01
  vehicle: 2020-toyota-camry
  category: fuel
  amount: 45.50
  mileage: 45000
```

### After Maintenance
1. Copy template: `cp templates/maintenance-log.yml maintenance/logs/YYYY-MM-DD-service.yml`
2. Fill in details
3. Commit: `git add . && git commit -m "Maintenance: oil change at 45k miles"`

### Monthly Tasks
1. Review spending: `python3 scripts/generate-report.py`
2. Update budget comparisons
3. Check maintenance schedule
4. Commit changes: `git add . && git commit -m "Monthly update: March 2024"`

## Git Best Practices

### Commit After Each Event
```bash
git add .
git commit -m "Maintenance: oil change at 45k miles"
git commit -m "Upgrade: installed cold air intake"
git commit -m "Insurance: renewed policy for 2024"
```

### Use Tags for Milestones
```bash
git tag -a v1.0-50k-miles -m "Reached 50,000 miles"
git tag -a v2024.01 -m "January 2024 snapshot"
```

### Push to Remote (Optional)
```bash
# Create private repo on GitHub/GitLab
git remote add origin git@github.com:yourusername/vehicle-management.git
git push -u origin main
```

## Automation Ideas

### Reminder System
Add to your crontab for monthly reminders:
```bash
# Edit crontab
crontab -e

# Add line (runs 1st of each month at 9am)
0 9 1 * * cd /path/to/vehicle-management && ./scripts/summary.sh | mail -s "Vehicle Maintenance Reminder" you@email.com
```

### Ansible Integration (Advanced)
If you want to automate backups or reporting:

```yaml
# example-playbook.yml
---
- name: Vehicle Management Backup
  hosts: localhost
  tasks:
    - name: Generate report
      command: python3 scripts/generate-report.py --format all
      args:
        chdir: /path/to/vehicle-management
        
    - name: Backup to NAS
      synchronize:
        src: /path/to/vehicle-management/
        dest: /mnt/nas/backups/vehicles/
        archive: yes
```

## Troubleshooting

### "No module named yaml"
Install PyYAML:
```bash
pip install pyyaml --break-system-packages
# or
pip3 install pyyaml --break-system-packages
```

### Scripts not executable
```bash
chmod +x scripts/*.sh scripts/*.py
```

### Can't find project root
Run scripts from project directory:
```bash
cd /path/to/vehicle-management
./scripts/summary.sh
```

## Next Steps

1. **Add insurance policies**: Copy `templates/insurance-policy.yml`
2. **Document upgrades**: Use `templates/upgrade-record.yml`
3. **Research parts**: Use `templates/research-template.yml`
4. **Create schedules**: Use `templates/maintenance-schedule.yml`
5. **Set up remote backup**: Push to private Git repository

## Getting Help

- Review README.md for full documentation
- Check templates/ for examples
- Review existing YAML structure for guidance
- All files use Infrastructure-as-Code principles you're familiar with

## Pro Tips

1. **Use descriptive commit messages** - Your future self will thank you
2. **Commit frequently** - After each maintenance, purchase, or change
3. **Tag important milestones** - 50k miles, yearly snapshots, etc.
4. **Keep receipts organized** - Name them to match log files
5. **Review quarterly** - Check budgets vs actual spending
6. **Back up regularly** - Push to remote git or backup to NAS
