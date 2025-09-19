# Cybersecurity AI Framework Agents v1.0

This directory contains specialized Claude Code sub-agents for cybersecurity operations, designed to work independently or integrate with the AI Development Framework.

## Agent Hierarchy

### Primary Orchestrator
1. **sec-orchestrator** - Master coordinator for complete security workflows

### Security Specialists (Phase-Based)
2. **sec-threat-analyst** - Phase 1: Threat intelligence and modeling
3. **sec-vuln-scanner** - Phase 2: Vulnerability discovery and assessment
4. **sec-incident-responder** - Phase 2-3: Incident response and containment
5. **sec-forensic-analyst** - Phase 2-3: Digital forensics and investigation
6. **sec-compliance-auditor** - Phase 3: Compliance verification and reporting
7. **sec-defense-engineer** - Phase 3: Security control implementation
8. **sec-risk-assessor** - Phase 4: Risk analysis and management

## Installation

### Standalone Setup
```bash
# Copy agents to Claude Code agents directory
cp agents/sec-*.md ~/.claude/agents/
```

### Combined Framework Setup
```bash
# Copy both framework agents
cp ../ai-development-framework/agents/*.md ~/.claude/agents/
cp agents/sec-*.md ~/.claude/agents/
```

## Usage Examples

### Security-Only Tasks
```bash
# Security assessment
/agents sec-orchestrator "Perform security assessment of our web application"

# Incident response
/agents sec-incident-responder "Investigate suspicious activity in auth logs"

# Compliance audit
/agents sec-compliance-auditor "Verify OWASP Top 10 compliance"
```

### Combined Framework Tasks
```bash
# Secure development
/agents framework-orchestrator "Implement user authentication with security review"
# Automatically triggers sec-vuln-scanner after implementation

# Security-driven refactoring
/agents sec-orchestrator "Find and fix security vulnerabilities in payment module"
# Automatically engages implementation-engineer for fixes
```

## Agent Capabilities

### sec-orchestrator
- Coordinates 15-step security workflow
- Manages security gate enforcement
- Integrates with development framework
- Generates comprehensive security reports

### sec-threat-analyst
- Threat modeling (STRIDE, DREAD)
- Attack surface mapping
- Threat intelligence integration
- Attack pattern recognition

### sec-vuln-scanner
- SAST/DAST automation
- CVE correlation
- Dependency scanning
- Configuration assessment

### sec-incident-responder
- Incident classification (NIST)
- Response plan execution
- Evidence preservation
- Recovery coordination

### sec-forensic-analyst
- Log correlation and analysis
- Artifact investigation
- Timeline reconstruction
- Root cause determination

### sec-compliance-auditor
- Standards verification (OWASP, CIS, NIST)
- Control effectiveness testing
- Gap analysis
- Audit trail generation

### sec-defense-engineer
- Security control implementation
- Secure coding enforcement
- Security tool integration
- Remediation automation

### sec-risk-assessor
- Risk scoring (CVSS, DREAD)
- Impact analysis
- Mitigation planning
- Risk register management

## Framework Integration Points

### Security Gates in Development
When AI Development Framework is present:
- Post-implementation vulnerability scanning
- Pre-commit security checks
- PR security review automation
- Deployment security validation

### Shared Workflows
- **Secure Feature Development**: framework-orchestrator → sec-vuln-scanner
- **Vulnerability Remediation**: sec-orchestrator → implementation-engineer
- **Security Testing**: test-specialist ↔ sec-vuln-scanner
- **Quality + Security**: quality-guardian + sec-compliance-auditor

## Security Standards

All agents enforce:
- OWASP Top 10 coverage
- CIS benchmark compliance
- Zero high/critical vulnerabilities
- Secure coding practices
- No hardcoded secrets
- Encryption for sensitive data

## Performance Targets

- **Threat Modeling**: 15-30 minutes
- **Vulnerability Scan**: 10-20 minutes
- **Incident Triage**: < 15 minutes
- **Compliance Check**: 20-30 minutes
- **Risk Assessment**: 10-15 minutes

## Quality Gates

### Security Requirements
- No critical vulnerabilities
- No exposed secrets
- OWASP compliance
- Secure defaults
- Defense in depth

### Compliance Requirements
- Industry standards met
- Audit trail complete
- Controls documented
- Risks assessed
- Metrics collected

## Agent Coordination Rules

### Within Cybersecurity Framework
- sec-orchestrator initiates security workflows
- Specialists report findings to orchestrator
- Security gates must pass before proceeding
- All phases completed sequentially
- Metrics collected throughout

### Cross-Framework Coordination
- Security agents can trigger development agents for fixes
- Development agents must pass security gates
- Shared metrics and reporting
- Combined retrospectives for improvements

---

*Framework Version: 1.0*
*Created: 2025-01-19*
*Compatible with: AI Development Framework v3.0*
*Claude Code CLI: Sub-agents feature required*