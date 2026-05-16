Dataset description

This repository contains anonymized processed datasets used for the retweet network and participation dynamics analyses.

Files:
- before_cluster_assignment_anonymized.csv
- after_cluster_assignment_anonymized.csv
- sankey_flows_anonymized.csv

Variables in cluster assignment files:
- anon_id:
  Anonymized user identifier generated using SHA256 hashing of the original account screen name.
- community_id:
  Original Louvain community ID.
- community_label:
  Interpreted discourse cluster label used in the manuscript.
  DB = debunker cluster.
  VH = vaccine-hesitant cluster.
  Others = minor communities.

Important notes:
- Original Twitter/X screen names, user IDs, profile information, and tweet texts are not included.
- Raw tweet contents are not redistributed due to platform policy and ethical considerations.
- Community IDs differ between the before- and after-coverage datasets because Louvain community detection assigns community IDs independently in each network.
- The same anonymization procedure was applied to both datasets, so the same account has the same anon_id across files.
