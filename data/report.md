# CMC → CoinGecko mapping report

Generated: 2026-12-26T10:13:46Z

## Match rate

| scope | accepted |
|---|---:|
| all | 5922/7626 (77.66%) |
| top 100 by CMC rank | 100/100 (100.00%) |
| top 1,000 by CMC rank | 977/1000 (97.70%) |
| top 5,000 by CMC rank | 4418/5000 (88.36%) |

## Gold set

Precision: 34/34 (100.0%)


## Coins

### By status

| value | count |
|---|---:|
| accepted | 5922 |
| unmatched | 1099 |
| ambiguous | 481 |
| flagged | 124 |

### By method

| value | count |
|---|---:|
| matched_contract | 5315 |
| matched_name_symbol | 510 |
| matched_name_price | 55 |
| matched_contract_other_network | 40 |
| override | 2 |

### By confidence (accepted)

| value | count |
|---|---:|
| high | 5827 |
| medium | 95 |

### By flag

| value | count |
|---|---:|
| name_mismatch | 1699 |
| ambiguous_multiple_candidates | 607 |
| symbol_mismatch | 135 |
| price_discrepancy | 124 |
| network_unmapped | 59 |
| matched_contract_other_network | 43 |
| many_to_one | 27 |
| mcap_discrepancy | 25 |
| no_market_data | 15 |

## Networks

### By status

| value | count |
|---|---:|
| accepted | 68 |
| needs_review | 31 |
| unmapped | 3 |

### By method (accepted)

| value | count |
|---|---:|
| chain_id+overlap | 54 |
| name+overlap | 14 |

## Thresholds

| setting | value |
|---|---:|
| network_min_overlap | 20 |
| network_lead_ratio | 2.0 |
| network_min_name_score | 70.0 |
| network_small_min_overlap | 3 |
| network_small_min_share | 0.5 |
| network_small_min_name_score | 90.0 |
| name_fuzzy_min | 85.0 |
| price_diff_pct | 5.0 |
| mcap_diff_pct | 25.0 |
| price_keep_diff_pct | 10.0 |
| mcap_keep_diff_pct | 50.0 |
| min_coin_count_ratio | 0.9 |
| max_match_rate_drop_pts | 2.0 |
| max_top1000_match_rate_drop_pts | 0.5 |
| max_cg_id_change_ratio | 0.01 |
