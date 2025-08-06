# SuperLiquidity Module for OpenLib.FunC

This module provides implementation of SuperLiquidity concept using GitHub reputation as microcollateral.

## Components

### github_reputation.fc
Implements reputation scoring system for GitHub accounts based on:
- Repository stars (40% weight)
- Followers count (30% weight)
- Contributions (20% weight)
- Account age (10% weight)

### superliquidity.fc
Main smart contract implementing:
- Transaction management
- State transitions
- Reputation verification
- Microcollateral handling

## Usage

```func
#include "contracts/superliquidity/github_reputation.fc";

;; Calculate reputation score
int score = calculate_reputation_score(
    stars, followers, contributions, account_age_days
);

;; Verify for collateral
int is_valid = verify_reputation_for_collateral(
    stars, followers, contributions, account_age_days, 
    required_score
);
```

## Testing

Run tests using:
```bash
func -SPA contracts/superliquidity/tests/github_reputation_tests.fc
```

## Security

- Minimum requirements prevent spam accounts
- Weighted scoring ensures balanced evaluation
- Transaction states prevent double-spending
- Trusted oracle required for GitHub data

## License

This module is released under the GPL-3.0 License.