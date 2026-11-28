# Edit pricing.c and replace the conflict with:
#define DISCOUNT_RATE 15

# Mark conflict as resolved and continue rebase
git add pricing.c
git rebase --continue

# To cancel the rebase instead:
git rebase --abort
