# Cybersecurity AI Agents Framework

A comprehensive cybersecurity AI agent framework designed for defensive security operations with Claude Code integration. This framework provides specialized AI agents for various cybersecurity domains, enabling automated security analysis, threat assessment, incident response, and compliance management.

## 🛡️ Framework Overview

This framework consists of 8 specialized cybersecurity agents that work together to provide comprehensive defensive security capabilities:

- **sec-orchestrator** - Master security coordinator and workflow manager
- **sec-threat-analyst** - Threat intelligence and modeling specialist
- **sec-vuln-scanner** - Vulnerability assessment and scanning expert
- **sec-incident-responder** - Incident response coordination specialist
- **sec-forensic-analyst** - Digital forensics and investigation expert
- **sec-compliance-auditor** - Compliance and standards verification specialist
- **sec-defense-engineer** - Security control implementation expert
- **sec-risk-assessor** - Risk analysis and management specialist

## 🎯 Key Features

- **Defensive Security Focus**: All agents are designed exclusively for defensive cybersecurity operations
- **Claude Code Integration**: Built to work seamlessly with Claude Code's agent system
- **Modular Architecture**: Use individual agents or combine them for comprehensive security workflows
- **Industry Standards**: Implements established security frameworks (NIST, ISO 27001, SOC 2, GDPR, etc.)
- **Automated Workflows**: 15-step security workflow that integrates with development processes
- **Comprehensive Coverage**: From threat modeling to incident response and compliance

## 🚀 Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/joaoariedi/cybersecurity-ai-agents.git
   cd cybersecurity-ai-agents
   ```

2. **Review the framework documentation**:
   - Read `CYBERSECURITY_AI_FRAMEWORK.md` for complete framework overview
   - Check `agents/README.md` for agent-specific guidance

3. **Choose your agents**:
   - Use individual agents for specific tasks
   - Use `sec-orchestrator` to coordinate multiple agents
   - Integrate with existing AI Development Framework workflows

## 📁 Project Structure

```
cybersecurity-ai-agents/
├── CYBERSECURITY_AI_FRAMEWORK.md  # Main framework documentation
├── LICENSE                        # MIT License
├── README.md                      # This file
└── agents/                        # Specialized security agents
    ├── README.md                  # Agent overview and usage guide
    ├── sec-orchestrator.md        # Master security coordinator
    ├── sec-threat-analyst.md      # Threat modeling and intelligence
    ├── sec-vuln-scanner.md        # Vulnerability scanning and assessment
    ├── sec-incident-responder.md  # Incident response coordination
    ├── sec-forensic-analyst.md    # Digital forensics specialist
    ├── sec-compliance-auditor.md  # Compliance verification
    ├── sec-defense-engineer.md    # Security control implementation
    └── sec-risk-assessor.md       # Risk analysis and management
```

## 🔧 Usage Examples

### Threat Assessment
```
Use sec-threat-analyst to analyze potential threats to your cloud infrastructure
Use sec-risk-assessor to quantify and prioritize identified risks
Use sec-defense-engineer to implement appropriate security controls
```

### Incident Response
```
Use sec-incident-responder to coordinate response activities
Use sec-forensic-analyst for detailed investigation and evidence collection
Use sec-compliance-auditor to assess regulatory impact
```

### Security Audit
```
Use sec-compliance-auditor for comprehensive compliance assessment
Use sec-vuln-scanner for technical vulnerability identification
Use sec-risk-assessor for risk-based prioritization of findings
```

## 🛠️ Integration with Claude Code

This framework is designed to work with Claude Code's agent system. Each agent includes:

- Structured YAML headers with agent metadata
- Detailed capability descriptions and examples
- Clear integration points with other agents
- Standardized input/output formats

To use with Claude Code:
1. Copy desired agent files to your Claude Code agents directory
2. Reference agents using the `Task` tool with appropriate `subagent_type`
3. Use `sec-orchestrator` for complex multi-agent workflows

## 🔒 Security Principles

- **Defensive Only**: No offensive or malicious capabilities
- **Privacy Focused**: Respects data privacy and protection requirements
- **Compliance Ready**: Built with regulatory frameworks in mind
- **Transparent**: Open source with clear documentation
- **Collaborative**: Designed for team-based security operations

## 📋 Supported Frameworks & Standards

- **NIST Cybersecurity Framework**
- **ISO 27001/27002**
- **SOC 2 Trust Services Criteria**
- **PCI DSS**
- **HIPAA Security Rule**
- **GDPR**
- **FedRAMP**
- **OWASP Security Guidelines**

## 🤝 Contributing

We welcome contributions from the cybersecurity community! Here's how you can help:

### Ways to Contribute

1. **Report Issues**: Found a bug or have a suggestion? Open an issue
2. **Improve Documentation**: Help make our docs clearer and more comprehensive
3. **Add New Agents**: Develop specialized agents for specific security domains
4. **Enhance Existing Agents**: Improve capabilities of current agents
5. **Create Workflows**: Develop example workflows and use cases
6. **Testing**: Help test agents in different environments and scenarios

### Contribution Guidelines

1. **Fork the repository** and create a feature branch
2. **Follow the existing agent structure** (YAML header + detailed instructions)
3. **Focus on defensive security** - no offensive capabilities
4. **Document your changes** thoroughly
5. **Test your contributions** in realistic scenarios
6. **Submit a pull request** with clear description of changes

### Agent Development Standards

- Use `sec-` prefix for all security agents
- Include comprehensive capability descriptions
- Provide practical usage examples
- Follow established security frameworks
- Maintain focus on defensive operations only
- Include proper error handling and edge cases

### Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Prioritize security and privacy
- Follow responsible disclosure for security issues
- Collaborate openly and transparently

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built for integration with [Claude Code](https://claude.ai/code)
- Inspired by industry-standard cybersecurity frameworks
- Designed for the global cybersecurity community

## 📞 Support

- **Issues**: Report bugs and feature requests via GitHub Issues
- **Discussions**: Join conversations in GitHub Discussions
- **Security Issues**: Report security vulnerabilities via private disclosure

---

**Disclaimer**: This framework is designed for defensive cybersecurity operations only. Users are responsible for ensuring compliance with applicable laws and regulations in their jurisdiction.