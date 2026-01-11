### Phase 1

1. Linux (Thinking like a system engineer)
	1. [[File System Hierarchy]].
	2. [[Filetypes, inodes, hard links vs symlinks]]
	3. [[Users, group, permission, umask]]
	4. [[Process lifecycle (fork, exec, signal)]]
	5. systemd
		1. [[units, targets, dependencies]]
		2. [[service failures and restart loops]]
	6. Logs
		1. [[journalctl deep usage]]
		2. [[app logs vs system logs]]
	7. Disk
		1. [[mount pionts, fstab awareness]]
		2. disk pressure and inode exhaustion
	8. Memory & CPU
		1. free, vmstat basics
		2. CPU logs vs CPU usage
	9. SSH
		1. key-based auth
		2. port forwarding use cases
	10. Common failures
		1. service not starting
		2. permission denied
		3. disk full
		4. high load
2. Bash & Automation Mindset
	1. Shell execution model
	2. Exit codes & error handling
	3. Variables, quoting, conditionals
	4. Loops & functions
	5. Positional parameters
	6. Pipes & redirection
	7. Cron & scheduling pitfalls
	8. Idempotent scripting mindset
	9. Logging in scripts
	10. Defensive scripting
3. Networking (Absolute Basics)
	1. OSI vs TCP/IP (practical mapping)
	2. IP addressing & CIDR
	3. Ports & sockets
	4. TCP handshake & common failures
	5. DNS
		1. resolution flow
		2. caching & TTL
	6. HTTP
		1. Request lifecycle
		2. headers, status codes
	7. HTTPS
		1. Certificates
		2. TLS termination
	8. Load Balancing
		1. L4 vs L7
		2. health checks
	9. Debugging Tools
		1. curl (advanced usage)
		2. dig/nslookup
		3. ss/netstat
		4. traceroute
		5. tcpdump (basic)
4. Git & Team Workflows
	1. Git internals (commit tree concept)
	2. Branching strategies (trunk-based vs feature)
	3. Merge vs rebase (when & why)
	4. Conflict resolution
	5. GitHub / GitLab / BitBucket
	6. PR review etiquette
	7. Commit hygiene
	8. Tagging & releases
	9. README writing (engineering communication)

### Phase 2

1. Containers (Docker Deep Reality)
	1. Why containers exist (VM pain)
	2. Image vs container vs runtime
	3. Dockerfile
		1. Layer caching
		2. ENTRYPOINT vs CMD
		3. env handling
	4. Multi-stage builds
	5. Image size & attack surface
	6. Volumes vs bind mounts
	7. Docker networking
	8. Docker Compose patterns
	9. Common failures
		1. Container exits
		2. port not exposed
		3. env misconfig
		4. dependency missing
2. Cloud Fundamentals (AWS / Azure / GCP)
	1. Shared responsibility model
	2. IAM
		1. users vs roles
		2. policies
		3. access boundaries
	3. EC2
		1. instance lifecycle
		2. security groups
	4. VPC
		1. CIDR planning
		2. public vs private subnets
		3. routing
	5. Storage
		1. S3 basics & policies
	6. Databases
		1. RDS awareness
	7. Registry
		1. ECR workflow
	8. Cost awareness
		1. Common mistakes
3. CI/CD (Delivery Engineering)
	1. CI vs CD
	2. Pipeline design principles
	3. Pipeline as code
	4. Build -> test -> scan -> artifact
	5. Secrets management
	6. Deployment strategies
		1. Rolling
		2. Blue-green
		3. Canary (conceptual)
	7. Rollback Mechanisms
	8. Failure handling
	9. Pipeline observability (logs / artifacts)
4. Azure DevOps (Enterprise Awareness)
	1. Why enterprises use it
	2. Pipelines YAML overview
	3. Repo + Boards basics
	4. Comparison with GitHub Actions

### Phase 3 (Cloud At Scale)

1. Infrastructure as Code (Terraform + Ansible)
	1. Declarative vs imperative
	2. Providers & resources
	3. Variables & outputs
	4. State
		1. Why it exists
		2. drift
	5. Modules
		1. Structure
		2. Reusability
	6. Environment Separation (Workspaces)
	7. Best Practices
		1. Naming
		2. Versioning
	8. Remote Backends
	9. Providers & Modules
2. Kubernetes (Operational, Not Theoritical) (Learn upto CKA Level)
	1. Why kubernetes exists
	2. Latest Versions / Migrations / Upgrade (v1.35)
	3. Cluster architecture (high-level)
	4. Pods & controllers
	5. Deployments vs StatefulSets
	6. Services & networking
	7. Ingress
	8. ConfigMaps & Secrets
	9. Storage
		1. PVCs
	10. Reliability
		1. Probes
		2. Resource limits
	11. kubectl
		1. describe
		2. logs
		3. exec
	12. Common failures
		1. CrashLoopBackOff
		2. image pull errors
		3. misconfigured services
3. Helm & GitOps
	1. Helm chart structure
	2. Values & templating
	3. Helm upgrades & rollbacks
	4. GitOps principles
	5. Argo CD
		1. sync
		2. drift correction
		3. rollback via Git
	6. End-to-end CI/CD Pipelines

### Phase 4 (Production Readiness)

1. Observability
	1. Metrics vs logs vs traces
	2. RED & USE signals
	3. Alerting philosophy
	4. Prometheus basics
	5. Grafana dashboards
	6. Logging patterns
	7. OpenTelemetry
		1. Why it exists
		2. traces flow
	8. Debugging with data
2. DevSevOps (Practical Security)
	1. Secrets hygiene
	2. Image scanning
	3. Dependency awareness
	4. K8s RBAC basics
	5. Least privilege mindset
	6. Supply chain awareness (SBOM)
3. Incident Response & SRE Basics
	1. On-call responsibility
	2. Incident lifecycle
	3. Postmortems
	4. Runbooks
	5. Reliability mindset
4. Job Readiness
	1. Resume with engineering impact (STAR method for resume)
	2. GitHub as portfolio
	3. Interview story building
	4. Debugging interviews
	5. System design basics (entry level)

### Bonus

#### Agentic AI For DevOps

1. Building Agents with Python
2. Deploying Agents at scale
3. MCP integration
4. Tools & Gateways
5. Project: DevOps Copilot Agent that reads logs or CI failures and suggests fixes
6. AIOps on AWS