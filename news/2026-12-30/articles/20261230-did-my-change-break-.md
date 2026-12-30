---
title: "Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong"
url: "https://arxiv.org/abs/2612.45641"
source: "arXiv CS.AI"
lang: "en"
published_at: "Wed, 30 Dec 2026 00:00:00 -0500"
scraped_at: "2026-12-30T07:15:55.734591+00:00"
user_topics:
  - ai_agents
auto_tags:
  - "#agent-evaluation"
  - "#benchmark"
  - "#research-paper"
  - "#reliability"
importance_score: 6
importance_reasoning: "에이전트 변경의 효과를 한 번의 시험으로 판단하는 관행을 2만8500건의 대화로 검증했다. 실무에 바로 적용할 수 있는 문제 제기다."
topic_scores:
  llm_models: 5
  ai_agents: 8
  ai_policy: 1
  ai_industry: 3
  ai_compute_energy: 1
  physical_ai: 1
  금융회사 AI: 1
  ai_workforce_training: 1
filter_criteria_version: "v1"
run_id: "run_20261230_161555"
---

# Did My Change Break the Agent? How Often Single-Run Testing Gets It Wrong

**Source**: arXiv CS.AI | **Published**: Wed, 30 Dec 2026 00:00:00 -0500 | **Topics**: ai_agents

## Summary
에이전트의 프롬프트나 도구, 모델을 바꾼 뒤 벤치마크를 전후 한 번씩만 돌려 판단하는 관행이 얼마나 자주 틀리는지 측정한 연구다. τ-bench 2.0 소매 과제에서 원본 에이전트와 똑같은 복제본, 현실적인 변경 13가지를 각각 10번씩 실행했다. 두 번째 공개 모델에서도 대부분을 반복해 모두 2만8500건의 대화를 채점했다.

## Key Points
- 단일 실행 전후 비교의 오판 빈도를 측정
- 현실적인 변경 13가지를 10번씩 실행
- 변경이 없는 복제본도 함께 비교
- 채점한 대화 2만8500건

## Why This Matters
에이전트는 같은 조건에서도 결과가 달라져 작은 점수 차이를 개선으로 오해하기 쉽다. 업무용 에이전트를 고칠 때 반복 시험이 필요하다는 근거가 된다.

[원문 읽기](https://arxiv.org/abs/2612.45641)
