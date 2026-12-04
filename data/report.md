# CMC → CoinGecko mapping report

Generated: 2026-12-04T04:29:13Z

## Match rate

| scope | accepted |
|---|---:|
| all | 6074/7760 (78.27%) |
| top 100 by CMC rank | 100/100 (100.00%) |
| top 1,000 by CMC rank | 977/1000 (97.70%) |
| top 5,000 by CMC rank | 4460/5000 (89.20%) |

## Gold set

Precision: 34/34 (100.0%)


## Coins

### By status

| value | count |
|---|---:|
| accepted | 6074 |
| unmatched | 1079 |
| ambiguous | 481 |
| flagged | 126 |

### By method

| value | count |
|---|---:|
| matched_contract | 5444 |
| matched_name_symbol | 523 |
| matched_name_price | 56 |
| matched_contract_other_network | 49 |
| override | 2 |

### By confidence (accepted)

| value | count |
|---|---:|
| high | 5969 |
| medium | 105 |

### By flag

| value | count |
|---|---:|
| name_mismatch | 1721 |
| ambiguous_multiple_candidates | 605 |
| symbol_mismatch | 140 |
| price_discrepancy | 124 |
| network_unmapped | 73 |
| matched_contract_other_network | 52 |
| many_to_one | 31 |
| mcap_discrepancy | 27 |
| no_market_data | 16 |

## Networks

### By status

| value | count |
|---|---:|
| accepted | 70 |
| needs_review | 31 |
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
