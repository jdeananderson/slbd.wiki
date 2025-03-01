# Security

- **Network Isolation**

  - The network namespace prevents processes from reaching outside networks.
  - Only `7lbd_server.js` listens on an external port, secured via the Spank plugin.

- **Authentication**

  - Open OnDemand's 2FA ensures only authorized access.
  - Each session uses a randomly generated password.

- **File Access Control**

  - SMBD server shares are accessible only within the namespace.
  - Windows VM accesses files as the user's identity.

## Security Model
- Overview of security architecture
- Trust boundaries
- Threat model

## Authentication
There are 3 different connectors, Guacamole, noVNC and TLS Proxy, and each of them have separate security measures associated with each individual connector.  None of the internal services like smbd, RDP, guacd, etc are directly exposed on the cluster's network.  All job processes can only talk in the job's network namespace, and require talking through a connector in order to communicate with the outside world.  



## Authorization
- Role-based access control
- Permission levels
- Access control lists

## Best Practices
1. Security Practice 1
   - Implementation
   - Rationale
   - Examples

2. Security Practice 2
   - Implementation
   - Rationale
   - Examples

## Known Issues
- Current security limitations
- Planned improvements
- Mitigations

## Reporting Vulnerabilities
- Security contact information
- Responsible disclosure policy
- Bug bounty program (if applicable)

---

