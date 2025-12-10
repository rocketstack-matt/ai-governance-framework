# CALM Architecture Models

This directory contains FINOS CALM (Common Architecture Language Model) representations of the AI governance framework's reference architectures.

## Overview

These CALM models provide machine-readable, standards-compliant representations of RAG (Retrieval-Augmented Generation) system architectures, enabling:

- **Automated validation** of architecture compliance
- **Risk mapping** to specific system components
- **Integration** with governance and compliance tools
- **Documentation generation** from a single source of truth
- **Cross-organization consistency** through standardized modeling

## Files

### `rag-system-v0.architecture.json`

Basic RAG system architecture without risk annotations. This model represents the structural components and relationships of a typical RAG system:

- **13 nodes** including actors, services, databases, and data assets
- **17 relationships** showing data flow and interactions
- **3 environments**: Data Processing, Instrumentation, and Inference (SaaS)

**Key Components:**
- Knowledge base preparation pipeline (raw data → processing → embeddings)
- User query interface and orchestration
- Embeddings and LLM inference endpoints
- Vector database for semantic retrieval

### `rag-system-v1-with-risks.architecture.json`

Enhanced RAG system architecture with AI governance risk annotations mapped to components. Includes all elements from v0 plus:

- **Risk metadata** on 12 components
- **23 unique risk identifiers** (RI-1 through RI-23)
- **Risk categories**: Data leakage, poisoning, testing, observability, access controls, agent security

**Risk Mapping Example:**
- `query-processing` node includes risks: RI-1 (data leakage), RI-2 (data poisoning), RI-4 (lack of observability), RI-16 (access control preservation), RI-17 (inadequate filtering)

## CALM Schema Compliance

Both architectures conform to FINOS CALM v1.1 specification:

```json
"$schema": "https://calm.finos.org/release/1.1/meta/calm.json"
```

## Validation

To validate these architectures using the CALM CLI:

```bash
# Install CALM CLI
npm install -g @finos/calm-cli

# Validate architecture
calm validate -a calm/rag-system-v0.architecture.json
calm validate -a calm/rag-system-v1-with-risks.architecture.json
```

## Node Types Used

- **actor**: External users interacting with the system
- **service**: Processing services and APIs
- **database**: Data storage systems (relational, vector)
- **data-asset**: Model weights and training data

## Relationship Types Used

- **interacts**: Actor-to-system interactions (user queries)
- **connects**: Point-to-point service connections with protocols (HTTPS, JDBC)

## Risk Framework Integration

The v1 architecture integrates with the AI Governance Framework risk catalog:

- **Risk IDs**: RI-1 through RI-23 mapped from `docs/_risks/`
- **Coverage**: Data security, model integrity, operational observability, agent security
- **Traceability**: Each risk annotation includes description for context

### Example Risk Annotations

```json
{
  "unique-id": "query-processing",
  "metadata": {
    "risks": ["RI-1", "RI-2", "RI-4", "RI-16", "RI-17"],
    "risk-description": "Data leakage, data poisoning, lack of observability, failure to preserve access controls, inadequate filtering"
  }
}
```

## Source Diagrams

These CALM models were converted from PlantUML C4 diagrams:

- Source: `diagrams/rag-system_v0-no-risks.puml`
- Source: `diagrams/rag-system_v1-with-risks.puml`

## Usage Examples

### Generate Documentation

```bash
calm docify -a calm/rag-system-v1-with-risks.architecture.json -o docs/calm-output/
```

### Query Nodes with Specific Risks

```bash
# Using jq to find all nodes with data leakage risk (RI-1)
jq '.nodes[] | select(.metadata.risks[]? == "RI-1") | .name' \
  calm/rag-system-v1-with-risks.architecture.json
```

### Extract Risk Summary

```bash
# Count risk occurrences across all nodes
jq '[.nodes[].metadata.risks[]?] | group_by(.) | map({risk: .[0], count: length})' \
  calm/rag-system-v1-with-risks.architecture.json
```

## Integration with Governance Framework

These CALM models support the AI Governance Framework by:

1. **Mapping risks to architecture**: Each component shows applicable risks
2. **Enabling automated checks**: Tools can validate risk coverage
3. **Supporting compliance**: Standardized format for audit and review
4. **Facilitating communication**: Common language across teams

## Future Enhancements

Potential extensions to these models:

- **Controls**: Add specific mitigation controls to nodes and relationships
- **Flows**: Model business processes through the architecture
- **Patterns**: Create reusable CALM patterns for RAG systems
- **Standards**: Define organization-specific extensions for AI system modeling

## References

- [FINOS CALM Specification](https://github.com/finos/calm)
- [CALM Documentation](https://calm.finos.org/)
- [AI Governance Framework](https://github.com/rocketstack-matt/ai-governance-framework)

## Contributing

When updating these architectures:

1. Maintain CALM schema compliance
2. Validate before committing: `calm validate -a <file>`
3. Update risk mappings when new risks are added to the framework
4. Keep synchronized with source PlantUML diagrams
5. Document any new node types or relationship patterns

## License

These CALM models are part of the AI Governance Framework and are licensed under the same terms (see root LICENSE file).
