# CMC → CoinGecko mapping report

Generated: 2026-12-16T14:32:33Z

## Match rate

| scope | accepted |
|---|---:|
| all | 5983/7678 (77.92%) |
| top 100 by CMC rank | 100/100 (100.00%) |
| top 1,000 by CMC rank | 978/1000 (97.80%) |
| top 5,000 by CMC rank | 4445/5000 (88.90%) |

## Gold set

Precision: 34/34 (100.0%)


## Coins

### By status

| value | count |
|---|---:|
| accepted | 5983 |
| unmatched | 1097 |
| ambiguous | 478 |
| flagged | 120 |

### By method

| value | count |
|---|---:|
| matched_contract | 5365 |
| matched_name_symbol | 518 |
| matched_name_price | 58 |
| matched_contract_other_network | 40 |
| override | 2 |

### By confidence (accepted)

| value | count |
|---|---:|
| high | 5885 |
| medium | 98 |

### By flag

| value | count |
|---|---:|
| name_mismatch | 1703 |
| ambiguous_multiple_candidates | 604 |
| symbol_mismatch | 138 |
| price_discrepancy | 122 |
| network_unmapped | 61 |
| matched_contract_other_network | 43 |
| many_to_one | 31 |
| mcap_discrepancy | 26 |
| no_market_data | 15 |

## Networks

### By status

| value | count |
|---|---:|
| accepted | 70 |
| needs_review | 32 |
| unmapped | 3 |

### By method (accepted)

| value | count |
|---|---:|
| chain_id+overlap | 55 |
| name+overlap | 14 |
| chain_id | 1 |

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
