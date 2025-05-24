To easily run checks on all rules in rules/ directory

```
cd validation

for file in ../rules/*.txt; do
  python validate_rules.py "$file" > "${file%.txt}_check.txt"
done

mv ../rules/*check.txt ../rules/checks/
```