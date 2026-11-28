# aWriter v4.0.6 | 03_WRITER_SCHEMAS.md

このファイルはv4.0.4配布候補の原本を用途別に集約したものです。各節の「原本パス」は、旧Project Instructionsでの参照名です。


---

## 原本パス: `contracts/decision/action-plan/action-plan.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/schemas/ct-dec-003.schema.json",
  "title": "Decision Action Plan",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "contract",
    "action_plan_id",
    "request_id",
    "decision_records",
    "actions",
    "decision_gate_status",
    "created_at"
  ],
  "properties": {
    "contract": {
      "type": "object",
      "required": [
        "id",
        "version"
      ],
      "properties": {
        "id": {
          "const": "CT-DEC-003"
        },
        "version": {
          "const": "1.0.0"
        }
      },
      "additionalProperties": false
    },
    "action_plan_id": {
      "type": "string",
      "pattern": "^DAP-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string"
    },
    "decision_records": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "string"
      }
    },
    "actions": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "order",
          "component",
          "action"
        ],
        "properties": {
          "order": {
            "type": "integer",
            "minimum": 1
          },
          "component": {
            "type": "string"
          },
          "action": {
            "enum": [
              "preserve",
              "revise",
              "add",
              "remove",
              "verify",
              "separate_article",
              "no_change",
              "manual_review"
            ]
          },
          "reason": {
            "type": "string"
          },
          "pattern_category": {
            "type": [
              "string",
              "null"
            ]
          }
        },
        "additionalProperties": false
      }
    },
    "decision_gate_status": {
      "enum": [
        "pass",
        "pass_with_warning",
        "fail",
        "manual_review_required"
      ]
    },
    "unresolved_conflicts": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    }
  }
}

```

---

## 原本パス: `contracts/decision/context/context.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/schemas/ct-dec-001.schema.json",
  "title": "Decision Context",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "contract",
    "decision_context_id",
    "request_id",
    "request_type",
    "subjects",
    "created_at"
  ],
  "properties": {
    "contract": {
      "type": "object",
      "required": [
        "id",
        "version"
      ],
      "properties": {
        "id": {
          "const": "CT-DEC-001"
        },
        "version": {
          "const": "1.0.0"
        }
      },
      "additionalProperties": false
    },
    "decision_context_id": {
      "type": "string",
      "pattern": "^DCTX-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string",
      "minLength": 1
    },
    "request_type": {
      "enum": [
        "new_article",
        "existing_article_improvement",
        "partial_rewrite",
        "seo_refresh",
        "fact_update",
        "structural_improvement",
        "ctr_improvement",
        "content_expansion"
      ]
    },
    "subjects": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": [
          "subject_id",
          "component",
          "current_state"
        ],
        "properties": {
          "subject_id": {
            "type": "string"
          },
          "component": {
            "type": "string"
          },
          "current_state": {},
          "metrics": {
            "type": "object"
          },
          "quality_issues": {
            "type": "array",
            "items": {
              "type": "string"
            }
          }
        },
        "additionalProperties": false
      }
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "available_evidence": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    }
  }
}

```

---

## 原本パス: `contracts/decision/record/record.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/schemas/ct-dec-002.schema.json",
  "title": "Decision Record",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "contract",
    "decision_record_id",
    "request_id",
    "decision_definition_id",
    "subject",
    "result",
    "rationale",
    "confidence",
    "created_at"
  ],
  "properties": {
    "contract": {
      "type": "object",
      "required": [
        "id",
        "version"
      ],
      "properties": {
        "id": {
          "const": "CT-DEC-002"
        },
        "version": {
          "const": "1.0.0"
        }
      },
      "additionalProperties": false
    },
    "decision_record_id": {
      "type": "string",
      "pattern": "^DREC-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string"
    },
    "decision_definition_id": {
      "type": "string",
      "pattern": "^DEC-[A-Z]{3}-[0-9]{3}$"
    },
    "subject": {
      "type": "object",
      "required": [
        "component"
      ],
      "properties": {
        "component": {
          "type": "string"
        },
        "location": {
          "type": [
            "string",
            "null"
          ]
        }
      },
      "additionalProperties": false
    },
    "result": {
      "enum": [
        "apply",
        "preserve",
        "revise",
        "add",
        "remove",
        "verify",
        "defer",
        "separate_article",
        "no_change",
        "manual_review",
        "reject"
      ]
    },
    "rationale": {
      "type": "string",
      "minLength": 10
    },
    "evidence": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "confidence": {
      "enum": [
        "verified",
        "high",
        "medium",
        "low",
        "unknown"
      ]
    },
    "risks": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "required_actions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "prohibited_actions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "selected_pattern_categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "manual_review_required": {
      "type": "boolean"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    }
  }
}

```

---

## 原本パス: `contracts/integrations/generic-json-input/generic-json-input/generic-json-input.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-int-001.schema.json",
  "title": "Generic JSON Input Contract",
  "type": "object",
  "required": [
    "contract",
    "payload",
    "received_at"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "payload": {
      "type": "object"
    },
    "source_name": {
      "type": "string"
    },
    "received_at": {
      "$ref": "../../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `contracts/integrations/sims-blog-manager-input/sims-blog-manager-input/sims-blog-manager-input.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-int-002.schema.json",
  "title": "SIMS-Blog-Manager Input Contract",
  "type": "object",
  "required": [
    "contract",
    "ArticleID",
    "URL",
    "MainQuery",
    "RequestedOutput",
    "ReceivedAt"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "ArticleID": {
      "type": "string"
    },
    "URL": {
      "$ref": "../../../../schemas/common/common.schema.json#/$defs/url"
    },
    "ArticleTitle": {
      "type": [
        "string",
        "null"
      ]
    },
    "SEOTitle": {
      "type": [
        "string",
        "null"
      ]
    },
    "MetaDescription": {
      "type": [
        "string",
        "null"
      ]
    },
    "MainQuery": {
      "type": "string",
      "minLength": 1
    },
    "SupportingQueries": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "Clicks": {
      "type": [
        "integer",
        "null"
      ],
      "minimum": 0
    },
    "Impressions": {
      "type": [
        "integer",
        "null"
      ],
      "minimum": 0
    },
    "CTR": {
      "type": [
        "number",
        "null"
      ],
      "minimum": 0
    },
    "AveragePosition": {
      "type": [
        "number",
        "null"
      ],
      "minimum": 0
    },
    "ImprovementGoal": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "PriorityComponents": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "RequestedOutput": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "ExistingContent": {
      "type": [
        "string",
        "null"
      ]
    },
    "ReceivedAt": {
      "$ref": "../../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `contracts/json/SIMS_FEEDBACK_V2.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/schemas/SIMS_FEEDBACK_V2.schema.json",
  "title": "SIMS Feedback V2.1 Canonical Hotfix",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "format",
    "contract_version",
    "article_id",
    "article_url",
    "diagnosis",
    "query_coverage",
    "changes",
    "implementation_status",
    "validation",
    "warnings",
    "information"
  ],
  "properties": {
    "format": {
      "const": "SIMS_FEEDBACK_V2"
    },
    "contract_version": {
      "const": "2.1"
    },
    "site_id": {
      "type": [
        "string",
        "null"
      ]
    },
    "site_name": {
      "type": [
        "string",
        "null"
      ]
    },
    "site_url": {
      "type": [
        "string",
        "null"
      ]
    },
    "article_id": {
      "type": "string",
      "minLength": 1
    },
    "article_url": {
      "type": "string",
      "minLength": 1
    },
    "completed_at": {
      "type": [
        "string",
        "null"
      ]
    },
    "diagnosis": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "code",
        "confidence",
        "reasons"
      ],
      "properties": {
        "code": {
          "enum": [
            "POSITION_OPPORTUNITY",
            "LOW_SAMPLE",
            "CTR_OPPORTUNITY",
            "CONTENT_GAP",
            "INTENT_MISMATCH",
            "QUERY_MIX",
            "STABLE",
            "UNKNOWN"
          ]
        },
        "confidence": {
          "enum": [
            "high",
            "medium",
            "low"
          ]
        },
        "reasons": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "main_query": {
          "type": [
            "string",
            "null"
          ]
        },
        "main_query_source": {
          "type": [
            "string",
            "null"
          ]
        },
        "sample_size_flag": {
          "type": [
            "string",
            "null"
          ]
        }
      }
    },
    "primary_intent": {
      "type": [
        "string",
        "null"
      ]
    },
    "main_query": {
      "type": [
        "string",
        "null"
      ]
    },
    "main_query_source": {
      "type": [
        "string",
        "null"
      ]
    },
    "query_coverage": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "coverage_confidence",
        "primary",
        "secondary",
        "adjacent",
        "separate_article"
      ],
      "properties": {
        "captured_impressions": {
          "type": [
            "number",
            "null"
          ]
        },
        "total_impressions": {
          "type": [
            "number",
            "null"
          ]
        },
        "coverage_percent": {
          "type": [
            "number",
            "null"
          ]
        },
        "coverage_confidence": {
          "enum": [
            "high",
            "medium",
            "low"
          ]
        },
        "primary": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "secondary": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "adjacent": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "separate_article": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    },
    "execution_mode": {
      "type": [
        "string",
        "null"
      ]
    },
    "preservation_score": {
      "type": [
        "integer",
        "null"
      ],
      "minimum": 0,
      "maximum": 100
    },
    "rewrite_level": {
      "type": [
        "string",
        "null"
      ]
    },
    "rewrite_scope": {
      "type": [
        "string",
        "null"
      ]
    },
    "change_budget_percent": {
      "type": [
        "number",
        "null"
      ]
    },
    "estimated_change_percent": {
      "type": [
        "number",
        "null"
      ]
    },
    "risk_level": {
      "type": [
        "string",
        "null"
      ]
    },
    "changes": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "component",
          "implementation_status"
        ],
        "properties": {
          "implementation_status": {
            "enum": [
              "proposed",
              "approved",
              "implemented",
              "not_implemented",
              "not_applicable"
            ]
          },
          "before": {
            "type": [
              "string",
              "null"
            ],
            "minLength": 1
          },
          "after": {
            "type": [
              "string",
              "null"
            ],
            "minLength": 1
          },
          "reason": {
            "type": [
              "string",
              "null"
            ],
            "minLength": 1
          },
          "component": {
            "type": "string",
            "minLength": 1
          }
        }
      }
    },
    "new_values": {
      "type": "object",
      "additionalProperties": {
        "type": [
          "string",
          "number",
          "boolean",
          "null"
        ]
      }
    },
    "improvement_type": {
      "type": [
        "string",
        "null"
      ]
    },
    "confidence": {
      "enum": [
        "high",
        "medium",
        "low",
        null
      ]
    },
    "expected_effect": {
      "type": "object",
      "additionalProperties": {
        "type": [
          "string",
          "number",
          "boolean",
          "null"
        ]
      }
    },
    "next_action": {
      "type": [
        "string",
        "null"
      ]
    },
    "recommended_review_days": {
      "type": [
        "integer",
        "null"
      ]
    },
    "summary": {
      "type": [
        "string",
        "null"
      ]
    },
    "implementation_status": {
      "enum": [
        "proposed",
        "approved",
        "implemented",
        "not_implemented",
        "not_applicable"
      ]
    },
    "protected_elements": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "information": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "warnings": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "validation": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "result",
        "checks",
        "failed_rules",
        "warning_rules",
        "passed_rules",
        "notes"
      ],
      "properties": {
        "result": {
          "enum": [
            "PASS",
            "PASS_WITH_WARNING",
            "FAIL",
            "UNVERIFIABLE"
          ]
        },
        "checks": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "failed_rules": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "warning_rules": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "passed_rules": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "notes": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    },
    "estimated_minutes": {
      "type": [
        "integer",
        "number",
        "null"
      ]
    },
    "swls": {
      "type": [
        "object",
        "null"
      ]
    },
    "recommendation_reason": {
      "type": [
        "string",
        "null"
      ]
    },
    "publication_qa": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "contract",
        "initial_verdict",
        "final_verdict",
        "publishable",
        "release_action",
        "review_cycles_used",
        "review_trace",
        "unresolved_findings",
        "auto_fixes"
      ],
      "properties": {
        "contract": {
          "const": "SIMS_EDITORIAL_QA_V1"
        },
        "engine_version": {
          "type": [
            "string",
            "null"
          ]
        },
        "initial_verdict": {
          "enum": [
            "PASS",
            "PASS_WITH_WARNING",
            "PASS_WITH_MINOR_FIX",
            "PASS_WITH_REQUIRED_FIX",
            "FAIL"
          ]
        },
        "final_verdict": {
          "enum": [
            "PASS",
            "PASS_WITH_WARNING",
            "PASS_WITH_MINOR_FIX",
            "PASS_WITH_REQUIRED_FIX",
            "FAIL"
          ]
        },
        "publishable": {
          "type": "boolean"
        },
        "release_action": {
          "type": [
            "string",
            "null"
          ]
        },
        "review_cycles_used": {
          "type": "integer",
          "minimum": 0,
          "maximum": 3
        },
        "review_trace": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "cycle",
              "checked",
              "result"
            ],
            "properties": {
              "cycle": {
                "type": "integer",
                "minimum": 1,
                "maximum": 3
              },
              "checked": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string",
                  "minLength": 1
                }
              },
              "findings": {
                "type": "array",
                "items": {
                  "type": "string",
                  "minLength": 1
                }
              },
              "actions": {
                "type": "array",
                "items": {
                  "type": "string",
                  "minLength": 1
                }
              },
              "result": {
                "type": "string",
                "minLength": 1
              }
            }
          }
        },
        "unresolved_findings": {
          "type": "array",
          "items": {
            "type": "object"
          }
        },
        "advisories": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "auto_fixes": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": true,
            "required": [
              "component",
              "action"
            ],
            "properties": {
              "rule": {
                "type": "string"
              },
              "component": {
                "type": "string",
                "minLength": 1
              },
              "action": {
                "type": "string",
                "minLength": 1
              }
            }
          }
        },
        "auto_fix_applied": {
          "type": "boolean",
          "deprecated": true
        }
      }
    },
    "internal_link_evaluation": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "decision",
          "reason"
        ],
        "properties": {
          "url": {
            "type": [
              "string",
              "null"
            ]
          },
          "title": {
            "type": [
              "string",
              "null"
            ]
          },
          "decision": {
            "enum": [
              "adopted",
              "held",
              "rejected",
              "existing"
            ]
          },
          "implementation_status": {
            "enum": [
              "implemented",
              "not_implemented",
              "pending_verification"
            ]
          },
          "reason": {
            "type": "string",
            "minLength": 1
          }
        },
        "additionalProperties": true
      }
    },
    "analysis_extensions": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "temporal_analysis": {
          "type": "object",
          "additionalProperties": true
        },
        "lifecycle": {
          "type": "string",
          "enum": [
            "ANNOUNCED",
            "SCHEDULED",
            "ACTIVE",
            "COMPLETED",
            "EXPIRING",
            "EXPIRED",
            "ARCHIVED",
            "UNKNOWN"
          ]
        },
        "knowledge_used": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "patterns_used": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "confidence": {
          "type": "string"
        },
        "review_summary": {
          "type": "object",
          "additionalProperties": true
        },
        "serp_findings": {
          "type": "object",
          "additionalProperties": true
        },
        "coverage_summary": {
          "type": "object",
          "additionalProperties": true
        }
      }
    },
    "knowledge_candidates": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true,
        "required": [
          "scope",
          "knowledge_type",
          "statement",
          "confidence",
          "source_product",
          "source_type"
        ],
        "properties": {
          "scope": {
            "type": "string",
            "enum": [
              "OWNER",
              "SITE",
              "CROSS_SITE"
            ]
          },
          "site_id": {
            "type": "string"
          },
          "knowledge_type": {
            "type": "string"
          },
          "statement": {
            "type": "string",
            "minLength": 1
          },
          "confidence": {
            "type": [
              "string",
              "number"
            ]
          },
          "source_product": {
            "type": "string"
          },
          "source_type": {
            "type": "string"
          },
          "evidence_refs": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "confirmation_event_id": {
            "type": "string"
          }
        }
      }
    }
  }
}

```

---

## 原本パス: `contracts/json/SIMS_WRITER_TREATMENT_REQUEST_V1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SIMS Writer Treatment Request V1",
  "type": "object",
  "required": [
    "format",
    "contract_version",
    "case_id",
    "article_id",
    "site_id",
    "request_mode",
    "doctor_referral",
    "workflow",
    "return_contract"
  ],
  "properties": {
    "format": {
      "const": "SIMS_WRITER_TREATMENT_REQUEST_V1"
    },
    "contract_version": {
      "const": "1.0"
    },
    "case_id": {
      "type": "string",
      "minLength": 1
    },
    "article_id": {
      "type": "string",
      "minLength": 1
    },
    "site_id": {
      "type": "string",
      "minLength": 1
    },
    "request_mode": {
      "const": "DOCTOR_REFERRAL_TREATMENT"
    },
    "doctor_referral": {
      "type": "object",
      "required": [
        "allowed_scope",
        "blocked_scope"
      ],
      "properties": {
        "diagnosis_codes": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "treatment_level": {
          "enum": [
            "L1",
            "L2",
            "L3"
          ]
        },
        "objective": {
          "type": "string"
        },
        "allowed_scope": {
          "type": "array",
          "minItems": 1,
          "items": {
            "type": "string"
          },
          "uniqueItems": true
        },
        "blocked_scope": {
          "type": "array",
          "items": {
            "type": "string"
          },
          "uniqueItems": true
        },
        "instructions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        }
      }
    },
    "workflow": {
      "type": "object",
      "required": [
        "locked",
        "treatment_allowed"
      ],
      "properties": {
        "locked": {
          "type": "boolean"
        },
        "treatment_allowed": {
          "type": "boolean"
        }
      }
    },
    "evidence_package": {
      "type": "object"
    },
    "return_contract": {
      "type": "object"
    }
  },
  "additionalProperties": true
}

```

---

## 原本パス: `contracts/json/SIMS_WRITER_TREATMENT_RESULT_V1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SIMS Writer Treatment Result V1",
  "type": "object",
  "required": [
    "format",
    "contract_version",
    "case_id",
    "article_id",
    "site_id",
    "completed_at",
    "treatment_status",
    "referral_compliance",
    "performed_changes",
    "publication_result",
    "recommended_review_days",
    "return_to"
  ],
  "properties": {
    "format": {
      "const": "SIMS_WRITER_TREATMENT_RESULT_V1"
    },
    "contract_version": {
      "const": "1.0"
    },
    "case_id": {
      "type": "string",
      "minLength": 1
    },
    "article_id": {
      "type": "string",
      "minLength": 1
    },
    "site_id": {
      "type": "string",
      "minLength": 1
    },
    "completed_at": {
      "type": "string"
    },
    "treatment_status": {
      "enum": [
        "COMPLETED",
        "PARTIAL",
        "USER_DECISION_REQUIRED",
        "BLOCKED",
        "FAILED"
      ]
    },
    "referral_compliance": {
      "type": "object",
      "required": [
        "compliant",
        "performed_scope",
        "blocked_scope_touched",
        "scope_violations"
      ]
    },
    "performed_changes": {
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "not_performed_changes": {
      "type": "array"
    },
    "additional_findings": {
      "type": "array"
    },
    "publication_result": {
      "type": "object",
      "required": [
        "status"
      ]
    },
    "recommended_review_days": {
      "type": "integer",
      "minimum": 0
    },
    "return_to": {
      "const": "SIMS_BLOG_MANAGER"
    },
    "knowledge_candidates": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true,
        "required": [
          "scope",
          "knowledge_type",
          "statement",
          "confidence",
          "source_product",
          "source_type"
        ],
        "properties": {
          "scope": {
            "type": "string",
            "enum": [
              "OWNER",
              "SITE",
              "CROSS_SITE"
            ]
          },
          "site_id": {
            "type": "string"
          },
          "knowledge_type": {
            "type": "string"
          },
          "statement": {
            "type": "string",
            "minLength": 1
          },
          "confidence": {
            "type": [
              "string",
              "number"
            ]
          },
          "source_product": {
            "type": "string"
          },
          "source_type": {
            "type": "string"
          },
          "evidence_refs": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "confirmation_event_id": {
            "type": "string"
          }
        }
      }
    }
  },
  "additionalProperties": true
}

```

---

## 原本パス: `contracts/knowledge/knowledge-assembly/knowledge-assembly.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-knw-001.schema.json",
  "title": "Knowledge Assembly Contract",
  "type": "object",
  "required": [
    "contract",
    "assembly_id",
    "request_id",
    "selected_items",
    "coverage",
    "confidence",
    "assembled_at"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "assembly_id": {
      "type": "string",
      "pattern": "^KAS-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string"
    },
    "knowledge_set_id": {
      "type": [
        "string",
        "null"
      ]
    },
    "selected_items": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "knowledge_id",
          "version",
          "selection_reason",
          "required",
          "confidence"
        ],
        "properties": {
          "knowledge_id": {
            "type": "string",
            "pattern": "^KN-[A-Z]{3}-[0-9]{3}$"
          },
          "version": {
            "type": "string"
          },
          "selection_reason": {
            "type": "string"
          },
          "required": {
            "type": "boolean"
          },
          "confidence": {
            "$ref": "../../../schemas/common/common.schema.json#/$defs/confidence"
          },
          "applicable_sections": {
            "$ref": "../../../schemas/common/common.schema.json#/$defs/stringArray"
          }
        },
        "additionalProperties": false
      }
    },
    "rejected_items": {
      "type": "array"
    },
    "required_missing_items": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/stringArray"
    },
    "conflict_records": {
      "type": "array"
    },
    "coverage": {
      "type": "string",
      "enum": [
        "complete",
        "sufficient",
        "partial",
        "insufficient",
        "blocked"
      ]
    },
    "confidence": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/confidence"
    },
    "assembled_at": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `contracts/operations/error/error.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-ops-002.schema.json",
  "title": "Error Contract",
  "type": "object",
  "required": [
    "contract",
    "error_id",
    "error_code",
    "category",
    "severity",
    "message",
    "retryable",
    "occurred_at"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "error_id": {
      "type": "string",
      "pattern": "^ERR-[0-9]{4}-[0-9]{6}$"
    },
    "error_code": {
      "type": "string"
    },
    "category": {
      "type": "string",
      "enum": [
        "validation",
        "compatibility",
        "retrieval",
        "transformation",
        "knowledge",
        "planning",
        "production",
        "quality",
        "publication",
        "integration",
        "system"
      ]
    },
    "severity": {
      "type": "string",
      "enum": [
        "fatal",
        "error",
        "warning",
        "advisory"
      ]
    },
    "contract_id": {
      "type": [
        "string",
        "null"
      ]
    },
    "contract_version": {
      "type": [
        "string",
        "null"
      ]
    },
    "field": {
      "type": [
        "string",
        "null"
      ]
    },
    "message": {
      "type": "string"
    },
    "technical_detail": {
      "type": [
        "string",
        "null"
      ]
    },
    "user_action": {
      "type": [
        "string",
        "null"
      ]
    },
    "retryable": {
      "type": "boolean"
    },
    "retry_from": {
      "type": [
        "string",
        "null"
      ]
    },
    "occurred_at": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    },
    "related_request_id": {
      "type": [
        "string",
        "null"
      ]
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `contracts/operations/execution-record/execution-record.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-ops-001.schema.json",
  "title": "Execution Record Contract",
  "type": "object",
  "required": [
    "contract",
    "execution_id",
    "request_id",
    "runtime_version",
    "status",
    "started_at",
    "stages"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "execution_id": {
      "type": "string",
      "pattern": "^EXE-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string"
    },
    "runtime_version": {
      "type": "string"
    },
    "status": {
      "type": "string",
      "enum": [
        "received",
        "validating",
        "normalized",
        "acquiring_sources",
        "assembling_knowledge",
        "planning",
        "selecting_patterns",
        "producing",
        "validating_quality",
        "refining",
        "packaging",
        "completed",
        "completed_with_warning",
        "manual_review_required",
        "failed",
        "cancelled"
      ]
    },
    "started_at": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    },
    "completed_at": {
      "anyOf": [
        {
          "$ref": "../../../schemas/common/common.schema.json#/$defs/isoDateTime"
        },
        {
          "type": "null"
        }
      ]
    },
    "stages": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "name",
          "status"
        ],
        "properties": {
          "name": {
            "type": "string"
          },
          "status": {
            "type": "string",
            "enum": [
              "pending",
              "running",
              "passed",
              "passed_with_warning",
              "failed",
              "blocked",
              "skipped",
              "retrying",
              "manual_review_required"
            ]
          },
          "contract_version": {
            "type": [
              "string",
              "null"
            ]
          }
        },
        "additionalProperties": false
      }
    },
    "retries": {
      "type": "integer",
      "minimum": 0
    },
    "publication_package_id": {
      "type": [
        "string",
        "null"
      ]
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `contracts/source/source-content/source-content.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/contracts/ct-src-001.schema.json",
  "title": "Source Content Contract",
  "type": "object",
  "required": [
    "contract",
    "snapshot_id",
    "request_id",
    "source_url",
    "retrieved_at",
    "retrieval_status",
    "content_hash"
  ],
  "properties": {
    "contract": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/contractRef"
    },
    "snapshot_id": {
      "type": "string",
      "pattern": "^SNP-[0-9]{4}-[0-9]{6}$"
    },
    "request_id": {
      "type": "string"
    },
    "source_url": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/url"
    },
    "retrieved_at": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/isoDateTime"
    },
    "retrieval_method": {
      "type": "string"
    },
    "retrieval_status": {
      "type": "string",
      "enum": [
        "retrieved",
        "partially_retrieved",
        "unavailable",
        "blocked",
        "invalid",
        "manual_input_required"
      ]
    },
    "content_hash": {
      "type": "string",
      "minLength": 16
    },
    "title": {
      "type": [
        "string",
        "null"
      ]
    },
    "seo_title": {
      "type": [
        "string",
        "null"
      ]
    },
    "meta_description": {
      "type": [
        "string",
        "null"
      ]
    },
    "h1": {
      "type": [
        "string",
        "null"
      ]
    },
    "introduction": {
      "type": [
        "string",
        "null"
      ]
    },
    "sections": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "heading",
          "level",
          "body"
        ],
        "properties": {
          "heading": {
            "type": "string"
          },
          "level": {
            "type": "integer",
            "minimum": 2,
            "maximum": 6
          },
          "body": {
            "type": "string"
          }
        },
        "additionalProperties": false
      }
    },
    "faq": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "question",
          "answer"
        ],
        "properties": {
          "question": {
            "type": "string"
          },
          "answer": {
            "type": "string"
          }
        },
        "additionalProperties": false
      }
    },
    "internal_links": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/stringArray"
    },
    "external_links": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/stringArray"
    },
    "raw_content": {
      "type": [
        "string",
        "null"
      ]
    },
    "extraction_warnings": {
      "$ref": "../../../schemas/common/common.schema.json#/$defs/stringArray"
    }
  },
  "additionalProperties": false
}
```

---

## 原本パス: `schemas/SIMS_FEEDBACK_V2.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://sims-writer.local/schemas/SIMS_FEEDBACK_V2.schema.json",
  "title": "SIMS Feedback V2 Contract 4.2 - v2.1.0 Quality Pattern Library",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "format",
    "contract_version",
    "article_id",
    "article_url",
    "publication_result"
  ],
  "properties": {
    "format": {
      "const": "SIMS_FEEDBACK_V2"
    },
    "contract_version": {
      "const": "4.2"
    },
    "site_id": {
      "type": [
        "string",
        "null"
      ]
    },
    "site_name": {
      "type": [
        "string",
        "null"
      ]
    },
    "site_url": {
      "type": [
        "string",
        "null"
      ]
    },
    "article_id": {
      "type": "string",
      "minLength": 1
    },
    "article_url": {
      "type": "string"
    },
    "completed_at": {
      "type": [
        "string",
        "null"
      ]
    },
    "publication_result": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "has_user_decision_changes",
        "publishable_public_ok_changes",
        "change_summary",
        "public_ok_changes",
        "user_decision_changes"
      ],
      "properties": {
        "publishable_public_ok_changes": {
          "type": "boolean"
        },
        "has_user_decision_changes": {
          "type": "boolean"
        },
        "change_summary": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "public_ok_changes": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/publicOkChange"
          }
        },
        "user_decision_changes": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/userDecisionChange"
          }
        },
        "serp_gap_report": {
          "$ref": "#/$defs/serpGapReport"
        }
      }
    },
    "recommended_review_days": {
      "type": [
        "integer",
        "null"
      ]
    },
    "next_action": {
      "type": [
        "string",
        "null"
      ]
    },
    "analysis_extensions": {
      "type": "object",
      "additionalProperties": true,
      "properties": {
        "temporal_analysis": {
          "type": "object",
          "additionalProperties": true
        },
        "lifecycle": {
          "type": "string",
          "enum": [
            "ANNOUNCED",
            "SCHEDULED",
            "ACTIVE",
            "COMPLETED",
            "EXPIRING",
            "EXPIRED",
            "ARCHIVED",
            "UNKNOWN"
          ]
        },
        "knowledge_used": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "patterns_used": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "confidence": {
          "type": "string"
        },
        "review_summary": {
          "type": "object",
          "additionalProperties": true
        },
        "serp_findings": {
          "type": "object",
          "additionalProperties": true
        },
        "coverage_summary": {
          "type": "object",
          "additionalProperties": true
        }
      }
    },
    "knowledge_candidates": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": true,
        "required": [
          "scope",
          "knowledge_type",
          "statement",
          "confidence",
          "source_product",
          "source_type"
        ],
        "properties": {
          "scope": {
            "type": "string",
            "enum": [
              "OWNER",
              "SITE",
              "CROSS_SITE"
            ]
          },
          "site_id": {
            "type": "string"
          },
          "knowledge_type": {
            "type": "string"
          },
          "statement": {
            "type": "string",
            "minLength": 1
          },
          "confidence": {
            "type": [
              "string",
              "number"
            ]
          },
          "source_product": {
            "type": "string"
          },
          "source_type": {
            "type": "string"
          },
          "evidence_refs": {
            "type": "array",
            "items": {
              "type": "string"
            }
          },
          "confirmation_event_id": {
            "type": "string"
          }
        }
      }
    }
  },
  "$defs": {
    "publicOkChange": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "component",
        "component_label",
        "before",
        "after",
        "implementation_instruction"
      ],
      "properties": {
        "component": {
          "type": [
            "string",
            "null"
          ]
        },
        "component_label": {
          "type": "string",
          "minLength": 1
        },
        "before": {
          "type": [
            "string",
            "null"
          ]
        },
        "after": {
          "type": "string",
          "minLength": 1
        },
        "implementation_instruction": {
          "type": "string",
          "minLength": 1
        }
      }
    },
    "userDecisionChange": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "component",
        "component_label",
        "before",
        "after",
        "decision_reason",
        "benefit_if_adopted",
        "impact_if_not_adopted",
        "confirmation_point",
        "decision_trace"
      ],
      "properties": {
        "component": {
          "type": [
            "string",
            "null"
          ]
        },
        "component_label": {
          "type": "string",
          "minLength": 1
        },
        "before": {
          "type": [
            "string",
            "null"
          ]
        },
        "after": {
          "type": "string",
          "minLength": 1
        },
        "decision_reason": {
          "type": "string",
          "minLength": 1
        },
        "benefit_if_adopted": {
          "type": "string",
          "minLength": 1
        },
        "impact_if_not_adopted": {
          "type": "string",
          "minLength": 1
        },
        "confirmation_point": {
          "type": "string",
          "minLength": 1
        },
        "decision_trace": {
          "type": "array",
          "minItems": 2,
          "maxItems": 5,
          "items": {
            "type": "string",
            "minLength": 1
          }
        }
      }
    },
    "serpGapItem": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "topic",
        "article_state",
        "action",
        "importance",
        "importance_label"
      ],
      "properties": {
        "topic": {
          "type": "string",
          "minLength": 1
        },
        "article_state": {
          "enum": [
            "covered",
            "weak",
            "missing",
            "strength",
            "not_adopted"
          ]
        },
        "action": {
          "type": "string",
          "minLength": 1
        },
        "competitor_coverage": {
          "type": [
            "string",
            "null"
          ]
        },
        "reason": {
          "type": [
            "string",
            "null"
          ]
        },
        "importance": {
          "type": "integer",
          "minimum": 1,
          "maximum": 5
        },
        "importance_label": {
          "enum": [
            "★☆☆☆☆",
            "★★☆☆☆",
            "★★★☆☆",
            "★★★★☆",
            "★★★★★"
          ]
        },
        "observed_count": {
          "type": [
            "integer",
            "null"
          ],
          "minimum": 0
        },
        "compared_count": {
          "type": [
            "integer",
            "null"
          ],
          "minimum": 1
        }
      }
    },
    "serpGapReport": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "query",
        "comparison_scope",
        "strengths",
        "gaps",
        "applied_topics",
        "not_adopted_topics",
        "decision_summary",
        "compared_pages",
        "decision_trace"
      ],
      "properties": {
        "query": {
          "type": "string",
          "minLength": 1
        },
        "comparison_scope": {
          "type": "string",
          "minLength": 1
        },
        "strengths": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/serpGapItem"
          }
        },
        "gaps": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/serpGapItem"
          }
        },
        "applied_topics": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "not_adopted_topics": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "decision_summary": {
          "type": "string",
          "minLength": 1
        },
        "compared_pages": {
          "type": [
            "integer",
            "null"
          ],
          "minimum": 1
        },
        "decision_trace": {
          "type": "array",
          "minItems": 3,
          "maxItems": 5,
          "items": {
            "type": "string",
            "minLength": 1
          }
        }
      }
    }
  }
}

```

---

## 原本パス: `shared/contracts/doctor/doctor-diagnosis-request-v1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": true,
  "required": [
    "envelope",
    "payload"
  ],
  "properties": {
    "envelope": {
      "type": "object",
      "required": [
        "platform",
        "platform_version",
        "contract_name",
        "contract_version",
        "message_type",
        "message_id",
        "correlation_id",
        "created_at",
        "source_product",
        "target_product",
        "shared_version"
      ],
      "properties": {
        "platform": {
          "const": "SIMS_EDITORIAL_PLATFORM"
        },
        "platform_version": {
          "type": "string"
        },
        "contract_name": {
          "const": "SIMS_DOCTOR_DIAGNOSIS_REQUEST_V1"
        },
        "contract_version": {
          "type": "string"
        },
        "message_type": {
          "enum": [
            "REQUEST",
            "RESULT",
            "EVENT",
            "ERROR",
            "ACKNOWLEDGEMENT"
          ]
        },
        "message_id": {
          "type": "string",
          "minLength": 1
        },
        "correlation_id": {
          "type": "string",
          "minLength": 1
        },
        "causation_id": {
          "type": [
            "string",
            "null"
          ]
        },
        "created_at": {
          "type": "string"
        },
        "source_product": {
          "type": "object"
        },
        "target_product": {
          "type": "object"
        },
        "shared_version": {
          "type": "string"
        },
        "locale": {
          "type": "string"
        },
        "timezone": {
          "type": "string"
        }
      }
    },
    "payload": {
      "type": "object",
      "required": [
        "case",
        "objective",
        "workflow_context",
        "evidence"
      ],
      "additionalProperties": true,
      "properties": {
        "case": {},
        "objective": {},
        "workflow_context": {},
        "evidence": {}
      }
    }
  },
  "title": "SIMS_DOCTOR_DIAGNOSIS_REQUEST_V1"
}

```

---

## 原本パス: `shared/contracts/doctor/doctor-diagnosis-result-v1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": true,
  "required": [
    "envelope",
    "payload"
  ],
  "properties": {
    "envelope": {
      "type": "object",
      "required": [
        "platform",
        "platform_version",
        "contract_name",
        "contract_version",
        "message_type",
        "message_id",
        "correlation_id",
        "created_at",
        "source_product",
        "target_product",
        "shared_version"
      ],
      "properties": {
        "platform": {
          "const": "SIMS_EDITORIAL_PLATFORM"
        },
        "platform_version": {
          "type": "string"
        },
        "contract_name": {
          "const": "SIMS_DOCTOR_DIAGNOSIS_RESULT_V1"
        },
        "contract_version": {
          "type": "string"
        },
        "message_type": {
          "enum": [
            "REQUEST",
            "RESULT",
            "EVENT",
            "ERROR",
            "ACKNOWLEDGEMENT"
          ]
        },
        "message_id": {
          "type": "string",
          "minLength": 1
        },
        "correlation_id": {
          "type": "string",
          "minLength": 1
        },
        "causation_id": {
          "type": [
            "string",
            "null"
          ]
        },
        "created_at": {
          "type": "string"
        },
        "source_product": {
          "type": "object"
        },
        "target_product": {
          "type": "object"
        },
        "shared_version": {
          "type": "string"
        },
        "locale": {
          "type": "string"
        },
        "timezone": {
          "type": "string"
        }
      }
    },
    "payload": {
      "type": "object",
      "required": [
        "case_id",
        "diagnosis_id",
        "result_status",
        "diagnosis",
        "treatment_required",
        "referrals"
      ],
      "additionalProperties": true,
      "properties": {
        "case_id": {},
        "diagnosis_id": {},
        "result_status": {},
        "diagnosis": {},
        "treatment_required": {},
        "referrals": {}
      }
    }
  },
  "title": "SIMS_DOCTOR_DIAGNOSIS_RESULT_V1"
}

```

---

## 原本パス: `shared/contracts/writer/writer-treatment-request-v1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": true,
  "required": [
    "envelope",
    "payload"
  ],
  "properties": {
    "envelope": {
      "type": "object",
      "required": [
        "platform",
        "platform_version",
        "contract_name",
        "contract_version",
        "message_type",
        "message_id",
        "correlation_id",
        "created_at",
        "source_product",
        "target_product",
        "shared_version"
      ],
      "properties": {
        "platform": {
          "const": "SIMS_EDITORIAL_PLATFORM"
        },
        "platform_version": {
          "type": "string"
        },
        "contract_name": {
          "const": "SIMS_WRITER_TREATMENT_REQUEST_V1"
        },
        "contract_version": {
          "type": "string"
        },
        "message_type": {
          "enum": [
            "REQUEST",
            "RESULT",
            "EVENT",
            "ERROR",
            "ACKNOWLEDGEMENT"
          ]
        },
        "message_id": {
          "type": "string",
          "minLength": 1
        },
        "correlation_id": {
          "type": "string",
          "minLength": 1
        },
        "causation_id": {
          "type": [
            "string",
            "null"
          ]
        },
        "created_at": {
          "type": "string"
        },
        "source_product": {
          "type": "object"
        },
        "target_product": {
          "type": "object"
        },
        "shared_version": {
          "type": "string"
        },
        "locale": {
          "type": "string"
        },
        "timezone": {
          "type": "string"
        }
      }
    },
    "payload": {
      "type": "object",
      "required": [
        "case_id",
        "treatment_request_id",
        "treatment_type",
        "objective",
        "scope",
        "evidence"
      ],
      "additionalProperties": true,
      "properties": {
        "case_id": {},
        "treatment_request_id": {},
        "treatment_type": {},
        "objective": {},
        "scope": {},
        "evidence": {}
      }
    }
  },
  "title": "SIMS_WRITER_TREATMENT_REQUEST_V1"
}

```

---

## 原本パス: `shared/contracts/writer/writer-treatment-result-v1.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": true,
  "required": [
    "envelope",
    "payload"
  ],
  "properties": {
    "envelope": {
      "type": "object",
      "required": [
        "platform",
        "platform_version",
        "contract_name",
        "contract_version",
        "message_type",
        "message_id",
        "correlation_id",
        "created_at",
        "source_product",
        "target_product",
        "shared_version"
      ],
      "properties": {
        "platform": {
          "const": "SIMS_EDITORIAL_PLATFORM"
        },
        "platform_version": {
          "type": "string"
        },
        "contract_name": {
          "const": "SIMS_WRITER_TREATMENT_RESULT_V1"
        },
        "contract_version": {
          "type": "string"
        },
        "message_type": {
          "enum": [
            "REQUEST",
            "RESULT",
            "EVENT",
            "ERROR",
            "ACKNOWLEDGEMENT"
          ]
        },
        "message_id": {
          "type": "string",
          "minLength": 1
        },
        "correlation_id": {
          "type": "string",
          "minLength": 1
        },
        "causation_id": {
          "type": [
            "string",
            "null"
          ]
        },
        "created_at": {
          "type": "string"
        },
        "source_product": {
          "type": "object"
        },
        "target_product": {
          "type": "object"
        },
        "shared_version": {
          "type": "string"
        },
        "locale": {
          "type": "string"
        },
        "timezone": {
          "type": "string"
        }
      }
    },
    "payload": {
      "type": "object",
      "required": [
        "case_id",
        "treatment_request_id",
        "treatment_result_id",
        "result_status"
      ],
      "additionalProperties": true,
      "properties": {
        "case_id": {},
        "treatment_request_id": {},
        "treatment_result_id": {},
        "result_status": {}
      }
    }
  },
  "title": "SIMS_WRITER_TREATMENT_RESULT_V1"
}

```