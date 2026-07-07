# Lessons Learned

This lab demonstrated the importance of asset discovery and network enumeration before vulnerability scanning.

## Key Lessons

- Vulnerability management begins with asset discovery.
- Nmap can be used to identify live systems on a network.
- Service enumeration helps identify exposed management protocols and applications.
- Windows Firewall settings can affect ping and discovery results.
- The `-Pn` option is useful when a host blocks ICMP but is still online.
- Open ports provide important context for vulnerability scanning and remediation planning.
- Scan outputs and screenshots are important evidence for a security portfolio.
- Documentation is just as important as the technical scan results.

## Professional Relevance

This project simulates the early workflow of a vulnerability management analyst or vulnerability engineer. Before scanning with tools like Nessus, Tenable, or ACAS, security teams need to understand what assets exist, what ports are exposed, and what services require deeper review.

## Next Lab

The next project will build on this discovery phase by performing a Nessus vulnerability scan against the discovered Windows and Linux targets.
