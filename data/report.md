# CMC → CoinGecko mapping report

Generated: 2026-12-11T19:45:54Z

## Match rate

| scope | accepted |
|---|---:|
| all | 6036/7731 (78.08%) |
| top 100 by CMC rank | 100/100 (100.00%) |
| top 1,000 by CMC rank | 976/1000 (97.60%) |
| top 5,000 by CMC rank | 4442/5000 (88.84%) |

## Gold set

Precision: 34/34 (100.0%)


## Coins

### By status

| value | count |
|---|---:|
| accepted | 6036 |
| unmatched | 1088 |
| ambiguous | 485 |
| flagged | 122 |

### By method

| value | count |
|---|---:|
| matched_contract | 5419 |
| matched_name_symbol | 520 |
| matched_name_price | 55 |
| matched_contract_other_network | 40 |
| override | 2 |

### By confidence (accepted)

| value | count |
|---|---:|
| high | 5941 |
| medium | 95 |

### By flag

| value | count |
|---|---:|
| name_mismatch | 1715 |
| ambiguous_multiple_candidates | 609 |
| symbol_mismatch | 141 |
| price_discrepancy | 123 |
| network_unmapped | 61 |
| matched_contract_other_network | 44 |
| many_to_one | 34 |
| mcap_discrepancy | 27 |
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
