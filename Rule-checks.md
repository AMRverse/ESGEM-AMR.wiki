To easily run checks on all rules in 

In validation directory,
for file in ../rules/*.txt; do
  python validate_rules.py "$file" > "${file%.txt}_check.txt"
done

mv ../rules/*check.txt ../rules/checks/