# JZRULE

Personal overlay rules for the YinXingHui Surge gateway.

This directory is the clean replacement layer for scattered legacy custom rules
in the repository root. Root-level files remain legacy compatibility sources.

Principles:

- Prefer maintained public upstream rules: Repcz (Surge + Mihomo), Sukka,
  Loyalsoldier, and pinned active ACL4SSR lists (`SteamCN.list`, `GoogleFCM.list`).
- 4A keeps only lightweight personal decisions and strict AI/anti-leak overlays.
  The nine large v1 gap-copy lists were removed; five legacy-upstream lists
  (`Google`, `Adobe`, `Sony`, `PrivateTracker`, `ChinaMedia`) remain read-only
  archived references directly in the main profile under `# [归档暂留观察]`.
- Do not mix policies inside one rule file. Surge binds the policy in the main config.
- Local network, DoH egress locks, device/process paths, and Tailscale rules stay
  in the Surge profile.
- Every list is plain rule syntax, uses lowercase domains, and includes
  `no-resolve` on IP/CIDR rules for native Surge and Mihomo compatibility.
