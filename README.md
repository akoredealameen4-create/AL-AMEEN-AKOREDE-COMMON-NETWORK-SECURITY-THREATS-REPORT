# AL-AMEEN-AKOREDE-COMMON-NETWORK-SECURITY-THREATS-REPORT
# Common Network Security Threats

> A research report on four common network security threats: denial of service, man in the middle attacks, IP spoofing, and DNS poisoning and spoofing.

## Table of Contents

- [Introduction](#introduction)
- [Scope and Method](#scope-and-method)
- [Key Terms](#key-terms)
- [1. Denial of Service and Distributed Denial of Service Attacks](#1-denial-of-service-and-distributed-denial-of-service-attacks)
- [2. Man in the Middle Attacks](#2-man-in-the-middle-attacks)
- [3. IP Spoofing](#3-ip-spoofing)
- [4. DNS Poisoning and DNS Spoofing](#4-dns-poisoning-and-dns-spoofing)
- [Threat Comparison](#threat-comparison)
- [How the Threats Connect](#how-the-threats-connect)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction

Organizations and individuals depend on connected systems for communication, commerce, and critical services. Attacks on networks can affect service availability, the confidentiality and integrity of data, and public trust. CISA defines a denial of service attack as an attack that prevents legitimate users from accessing information systems, devices, or network resources.[^1] Public incidents show the scale such attacks can reach. In 2016, attacks on DNS provider Dyn disrupted name resolution for many well known websites.[^2] In 2018, an attack on GitHub peaked at 1.35 terabits per second.[^3] This report examines four common network threats, explains how they work, describes documented incidents and potential impacts, and presents practical mitigation strategies.

## Scope and Method

- This report focuses on network level threats and defensive measures.
- It does not provide instructions for carrying out attacks.
- Technical claims and incident descriptions are supported by CISA, NIST, the IETF, academic research, or reports from affected organizations.
- Mitigations reduce risk but do not guarantee protection.
- Difficulty and mitigation ratings are general assessments. Actual circumstances depend on the attacker, target, and environment.

## Key Terms

| Term | Meaning |
|---|---|
| Botnet | A group of compromised devices controlled remotely by an attacker |
| IoT | Internet of Things, meaning connected devices such as cameras, routers, and sensors |
| TLS | Transport Layer Security, the encryption protocol used by HTTPS |
| Certificate authority | An organization or system that issues digital certificates used to establish identity |
| DNS | Domain Name System, which maps domain names to IP addresses |
| DNSSEC | DNS Security Extensions, which use digital signatures to help validate DNS data |
| Amplification | A technique that causes a third party server to send a much larger response than the request it received |

## 1. Denial of Service and Distributed Denial of Service Attacks

### 1.1 Definitions and How They Work

A **denial of service attack**, or DoS attack, attempts to make a system, device, or network resource unavailable to legitimate users.[^1] A **distributed denial of service attack**, or DDoS attack, has the same goal but sends traffic from many systems at once.

| Aspect | DoS | DDoS |
|---|---|---|
| Traffic sources | One or a few sources | Many sources, sometimes thousands or more |
| Filtering | Blocking a source may help | Filtering is harder because traffic comes from many sources |
| Common sources | A single system or network | Botnets or abused third party servers |

DDoS attacks can use different methods:

- **Volumetric floods** attempt to consume network bandwidth.
- **Resource exhaustion attacks** overload servers, network devices, or application software.
- **Reflection and amplification attacks** use third party servers to send traffic to the target. These attacks often rely on forged source IP addresses, discussed in [Section 3](#3-ip-spoofing).
- **Botnets** provide large numbers of devices that send attack traffic. The Mirai botnet, for example, infected large numbers of poorly secured IoT devices.[^4]

### 1.2 Documented Incident: Dyn, October 21, 2016

On October 21, 2016, DNS provider Dyn experienced a series of DDoS attacks. The attacks disrupted name resolution for Dyn customers, including major websites and online services. The Mirai botnet was identified as a source of the attack activity.[^2][^4]

**Analysis:** The incident illustrates concentration risk. Many organizations depended on a single DNS provider, so an attack against that provider affected access to numerous separate websites, even though those websites were not all attacked directly.

### 1.3 Impact

- **Operational impact:** Users may be unable to reach websites, applications, or network services. In the Dyn incident, DNS disruption affected access to many customer services.[^2]
- **Financial impact:** Downtime can result in lost transactions, response costs, and emergency mitigation expenses. The cited sources do not establish a single reliable cost figure for the Dyn incident, so no estimate is included here.
- **Reputational impact:** Repeated or prolonged outages can reduce customer confidence.
- **Secondary risk:** Incident responders may be occupied with restoring availability. Organizations should continue monitoring for other suspicious activity during an attack.

### 1.4 Mitigation Strategies

1. **Use a DDoS protection service.**  
   CISA recommends services that detect abnormal traffic and redirect or filter it before it overwhelms an organization’s network.[^1] Large providers may have greater capacity to absorb floods than a single organization. Protection arrangements should be established before an incident. Application layer attacks that resemble normal requests can still be difficult to distinguish from legitimate traffic.

2. **Prepare and rehearse an incident response plan.**  
   A response plan should identify who makes decisions, how teams communicate, how traffic can be rerouted, and how services will be restored. CISA recommends preparing disaster recovery and response procedures for DDoS incidents.[^1] A plan can reduce confusion and shorten response time, but it does not stop the attack by itself.

3. **Secure devices that could be recruited into botnets.**  
   The Mirai research documents how poorly secured IoT devices were recruited into a large botnet.[^4] Changing default credentials, applying updates, disabling unneeded services, and preventing direct internet access to management interfaces can make devices harder to compromise. These practices reduce the number of devices available to attackers but do not protect an organization from every external botnet.

## 2. Man in the Middle Attacks

### 2.1 How the Attack Works

In a **man in the middle attack**, or MITM attack, an attacker positions themselves between two communicating parties. The attacker may be able to observe or change traffic, depending on how the connection is established and protected.

An attacker may try to gain a position in the communication path by using:

- A rogue or compromised network
- Traffic redirection, including malicious DNS changes
- Malware or other software on an endpoint
- A compromised certificate authority or a malicious certificate installed on a device

### 2.2 Why Encryption and Certificate Validation Matter

TLS encrypts traffic and uses certificates to help a client verify the identity of a server. When TLS is configured properly and certificates are validated, an attacker on the network path generally cannot read or change the protected traffic without detection.

MITM attacks become more practical when:

- A connection uses unencrypted protocols
- A user ignores or accepts a certificate warning
- A device trusts a malicious certificate
- The endpoint itself is compromised

NIST provides guidance on selecting and configuring TLS, including certificate management and protocol configuration.[^5]

### 2.3 Documented Example: Lenovo Superfish, 2015

In February 2015, US CERT published an alert about Superfish VisualDiscovery software that Lenovo had preinstalled on some consumer PCs. The software intercepted web traffic to deliver targeted advertisements. To intercept HTTPS traffic, it installed a trusted root certificate that was not unique to each device. US CERT described the behavior as a classic man in the middle attack. Because the software installed a certificate trusted by the browser, users could receive no browser warning that their traffic was being intercepted.[^6]

US CERT warned that an attacker could potentially use the certificate to read encrypted browser traffic or impersonate websites.[^6]

### 2.4 Impact

- **Individuals:** Intercepted traffic may expose credentials, private messages, financial information, or browsing activity.
- **Organizations:** Interception can compromise the confidentiality and integrity of internal or customer communications.
- **Trust in security indicators:** The Superfish case demonstrates that the absence of a browser warning does not guarantee that a connection is trustworthy.[^6]

### 2.5 Mitigation Strategies

1. **Use modern TLS and validate certificates.**  
   Configure services to use current TLS versions and require clients to validate certificates. Proper TLS makes it significantly harder for an on path attacker to read or modify traffic. It cannot protect a device that already trusts a malicious certificate or has been compromised.[^5]

2. **Control certificate trust stores.**  
   Managed devices should be checked for unexpected root certificates. Remove unapproved certificates and software that adds them. The Superfish alert described how an installed root certificate enabled interception, so certificate inventory and control are important defenses.[^6]

3. **Remove unencrypted communication paths and prevent warning bypass.**  
   Use HTTPS for web services and secure alternatives for other communication wherever available. Browser policies and user education can discourage users from bypassing certificate warnings. This is not sufficient on its own because, as the Superfish case showed, maliciously trusted certificates may prevent warnings from appearing.

## 3. IP Spoofing

### 3.1 What It Is

**IP spoofing** is the practice of sending IP packets with a forged source address so that they appear to come from a different host. IP source addresses are not authenticated by the basic IP protocol. Filtering at network boundaries can help prevent packets with invalid source addresses from entering or leaving a network.[^7]

### 3.2 What Spoofing Can and Cannot Do

| IP spoofing can | IP spoofing cannot do by itself |
|---|---|
| Make traffic appear to come from a different source address | Give an attacker access to a system |
| Hide the true origin of some traffic | Let the attacker receive responses sent to the forged address |
| Help direct reflected responses at a victim | Defeat authentication or encryption |
| Support reflection and amplification attacks | Prove that the forged source system sent the traffic |

Spoofing is most useful in attacks where the attacker does not need to receive the reply, such as traffic floods and reflection attacks. Source address forgery is different from gaining access to a system. Access usually requires a separate weakness, such as stolen credentials or vulnerable software.

### 3.3 Documented Incident: GitHub Memcached Attack, February 28, 2018

GitHub’s incident report describes a DDoS amplification attack that abused internet accessible memcached servers with UDP support enabled. The attack used forged source addresses so that the servers sent their responses to GitHub. The responses were much larger than the requests that triggered them. GitHub reported that the attack peaked at 1.35 terabits per second and 126.9 million packets per second.[^3]

### 3.4 Impact

- **Traceability:** Forged source addresses can make it harder to identify the real origin of traffic.
- **Attack scale:** Amplification can turn relatively small requests into a much larger flood directed at a victim.[^3]
- **Third party harm:** Exposed servers may be misused as reflectors, affecting both the victim and the owners of the servers involved.

### 3.5 Mitigation Strategies

1. **Use ingress and egress filtering.**  
   BCP 38 describes filtering traffic so that packets with source addresses that are not legitimate for a network are dropped.[^7] Ingress filtering by a provider can reduce spoofed traffic reaching customers. Egress filtering by an organization can prevent its own systems from sending packets with forged source addresses. The protection is strongest when many network operators deploy it.

2. **Close or restrict reflection capable services.**  
   The GitHub attack abused memcached servers that were exposed to the public internet with UDP enabled.[^3] Disable unneeded UDP services and block access to services that should only be available internally. This protects the systems an organization administers, but it cannot prevent abuse of servers managed by others.

3. **Use network boundary controls and upstream DDoS support.**  
   Network filtering and segmentation can limit where suspicious traffic enters an environment. Organizations should also establish arrangements with network providers or DDoS protection services so large attacks can be filtered upstream. Upstream capacity is finite, so plans and service arrangements should be made before an incident.

## 4. DNS Poisoning and DNS Spoofing

### 4.1 Terms and Techniques

The **Domain Name System**, or DNS, translates domain names such as `example.com` into IP addresses. **DNS spoofing** is a broad term for causing a client to receive a false DNS answer. DNS poisoning is often used to describe false data placed in a resolver’s cache.

| Technique | Description |
|---|---|
| Cache poisoning | False data is placed in a resolver cache so later users receive incorrect answers |
| Compromised DNS records or credentials | An attacker gains access to an account or system and changes legitimate DNS records |
| Malicious DNS infrastructure | A client is configured or redirected to use a resolver controlled by an attacker |
| Local tampering | DNS settings or local name resolution data on a device are changed |

NIST’s DNS deployment guidance covers measures for securing DNS, including data integrity and source authentication.[^8]

### 4.2 Documented Example: DNS Infrastructure Hijacking Campaign

CISA Alert AA19-024A describes a global DNS infrastructure hijacking campaign. Attackers used compromised credentials to change where domain name records resolved. They modified records such as A, MX, or NS records so that users were directed to attacker controlled infrastructure. CISA also reported that valid encryption certificates were obtained for affected domain names, which could enable man in the middle attacks.[^9]

### 4.3 Impact

- **Users:** Users may be redirected to fraudulent websites or have their traffic intercepted.
- **Organizations:** Attackers may redirect email, web, or other services by changing DNS records.
- **Trust in encrypted connections:** Valid certificates for hijacked domains can help attackers intercept traffic without the usual certificate warning.[^9]

### 4.4 Mitigation Strategies

1. **Protect accounts that control DNS records.**  
   Use multifactor authentication, restrict administrative access, use unique credentials, and enable alerts for DNS record changes. These steps reduce the risk of an attacker silently changing records through a compromised account. They do not prevent every form of DNS cache poisoning or compromise of a third party resolver.

2. **Use DNSSEC validation.**  
   DNSSEC uses digital signatures to help validating resolvers detect forged DNS data for signed domains.[^8] DNSSEC does not prevent every DNS related attack. It does not stop an attacker from changing records through a legitimate compromised account, fix misconfigured endpoints, or prevent denial of service. It also depends on correct signing and validation.

3. **Use trusted resolvers, endpoint controls, and monitoring.**  
   Configure managed devices to use approved internal or reputable DNS resolvers. Monitor for unexpected changes to DNS settings and review DNS logs for unusual destinations or patterns. NIST’s current DNS deployment guide provides guidance for securing DNS deployments.[^8] These controls depend on endpoint management and may not cover unmanaged devices.

## Threat Comparison

| Threat | Attack vector | Who is at risk | Difficulty to execute | Ease of mitigation |
|---|---|---|---|---|
| DoS or DDoS | Traffic floods from one or many sources, botnets, or amplification | Internet facing services and organizations that depend on availability | **Medium.** Basic attacks may be accessible, while large attacks require more resources or compromised devices | **Medium.** Protection services and response planning help, but large or application layer attacks can remain difficult |
| Man in the middle | Interception on a network path, rogue networks, traffic redirection, or compromised certificate trust | Users on untrusted networks and organizations with unencrypted or poorly validated traffic | **Medium.** The attacker needs a suitable network position or a failure in trust or endpoint security | **Medium.** TLS and certificate controls help substantially, but compromised endpoints or trust stores remain concerns |
| IP spoofing | Forged source addresses, often used for floods and reflection | Targets of floods and networks that permit spoofed traffic | **Low to Medium.** Forging a source address is straightforward, but useful attacks often require additional infrastructure or techniques | **Medium.** Filtering helps, but broad adoption across networks is needed |
| DNS poisoning or spoofing | Forged DNS responses, compromised DNS records or credentials, malicious resolvers, or local tampering | Users and organizations that depend on DNS | **Medium.** Execution depends on the attacker’s access, resolver weaknesses, or the chosen technique | **Medium.** DNSSEC, account security, trusted resolvers, and monitoring help, but do not cover every technique |

These ratings are general assessments, not measurements from the cited sources. Actual difficulty and mitigation depend on the attacker’s capabilities, target defenses, and network environment.

## How the Threats Connect

- **IP spoofing can enable DDoS amplification.** The GitHub attack used forged source addresses to direct amplified traffic at the victim.[^3]
- **DNS can be both a target and a tool.** The Dyn incident targeted a DNS provider, while the campaign described by CISA used DNS changes to redirect users.[^2][^9]
- **DNS tampering can enable man in the middle attacks.** CISA reported that valid certificates obtained for hijacked domains could support interception of traffic.[^9]
- **Layered defenses are necessary.** TLS, DNSSEC, source address filtering, DDoS protection, and account security address different parts of the problem. No single control protects against every threat.

## Conclusion

1. **Prepare for availability attacks before they happen.** Arrange DDoS protection, maintain and rehearse an incident response plan, and secure IoT and edge devices so they are less likely to be recruited into botnets.[^1][^4]
2. **Protect network boundaries and trusted connections.** Use modern TLS, manage certificate trust stores, apply ingress and egress filtering, and close services that could be abused for reflection.[^3][^5][^7]
3. **Secure and monitor DNS.** Protect accounts that control DNS records, monitor for unexpected changes, and use DNSSEC validation alongside other controls.[^8][^9]

## References

1. Cybersecurity and Infrastructure Security Agency. “Understanding Denial-of-Service Attacks.” February 1, 2021. [https://www.cisa.gov/news-events/news/understanding-denial-service-attacks](https://www.cisa.gov/news-events/news/understanding-denial-service-attacks)
2. Dyn. “Dyn Analysis Summary of Friday October 21 Attack.” October 26, 2016. [https://dyn.com/blog/dyn-analysis-summary-of-friday-october-21-attack/](https://dyn.com/blog/dyn-analysis-summary-of-friday-october-21-attack/)
3. GitHub Engineering. “February 28th DDoS Incident Report.” March 1, 2018. [https://github.blog/news-insights/company-news/ddos-incident-report/](https://github.blog/news-insights/company-news/ddos-incident-report/)
4. Antonakakis, M., et al. “Understanding the Mirai Botnet.” USENIX Security Symposium, 2017. [https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf](https://www.usenix.org/system/files/conference/usenixsecurity17/sec17-antonakakis.pdf)
5. McKay, K. and Cooper, D. National Institute of Standards and Technology. “Guidelines for the Selection, Configuration, and Use of Transport Layer Security (TLS) Implementations.” NIST SP 800-52 Revision 2, August 2019. [https://csrc.nist.gov/pubs/sp/800/52/r2/final](https://csrc.nist.gov/pubs/sp/800/52/r2/final)
6. US Computer Emergency Readiness Team. “Lenovo Superfish Adware Vulnerable to HTTPS Spoofing.” Alert TA15-051A, February 2015, revised September 30, 2016. [https://www.cisa.gov/news-events/alerts/2015/02/20/lenovo-superfish-adware-vulnerable-https-spoofing](https://www.cisa.gov/news-events/alerts/2015/02/20/lenovo-superfish-adware-vulnerable-https-spoofing)
7. Ferguson, P. and Senie, D. Internet Engineering Task Force. “Network Ingress Filtering: Defeating Denial of Service Attacks Which Employ IP Source Address Spoofing.” RFC 2827, BCP 38, May 2000. [https://datatracker.ietf.org/doc/html/rfc2827](https://datatracker.ietf.org/doc/html/rfc2827)
8. National Institute of Standards and Technology. “Secure Domain Name System (DNS) Deployment Guide.” NIST SP 800-81 Revision 3, March 2026. [https://csrc.nist.gov/pubs/sp/800/81/r3/final](https://csrc.nist.gov/pubs/sp/800/81/r3/final)
9. Cybersecurity and Infrastructure Security Agency. “DNS Infrastructure Hijacking Campaign.” Alert AA19-024A, revised February 13, 2019. [https://www.cisa.gov/news-events/cybersecurity-advisories/aa19-024a](https://www.cisa.gov/news-events/cybersecurity-advisories/aa19-024a)

[^1]: Cybersecurity and Infrastructure Security Agency, “Understanding Denial-of-Service Attacks.”
[^2]: Dyn, “Dyn Analysis Summary of Friday October 21 Attack.”
[^3]: GitHub Engineering, “February 28th DDoS Incident Report.”
[^4]: Antonakakis et al., “Understanding the Mirai Botnet.”
[^5]: McKay and Cooper, NIST SP 800-52 Revision 2.
[^6]: US-CERT, “Lenovo Superfish Adware Vulnerable to HTTPS Spoofing.”
[^7]: Ferguson and Senie, RFC 2827.
[^8]: NIST SP 800-81 Revision 3.
[^9]: CISA Alert AA19-024A.
