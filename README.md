I work on DFIR triage, autonomous penetration testing, and detection and security automation.
In the agent work the model proposes and ordinary code checks it: a signed warrant, a hash chain, a scope check, an evaluator with no model call.
Each project below states its limits and links to the code behind its claims.

I'm looking for a security engineering role in security automation, detection, incident response or AI security.
Anywhere in the US, on-site, hybrid or remote.

### Selected work

**[FIND EVIL!](https://github.com/Cosmic-Arch69/findevil)**: a DFIR triage agent that cannot say more than the evidence does.

- Design: a worker runs one tool behind a signed one-time warrant, and every case event goes into a hash-chained ledger.
- Status: suspended since July 2026. It is not a finished analyst, and the tests check the gates, not the forensics.
- Proof: [warrant signing](https://github.com/Cosmic-Arch69/findevil/blob/main/l14_0_warrant_signing.py), [ledger](https://github.com/Cosmic-Arch69/findevil/blob/main/kernel/ledger.py), [tamper test](https://github.com/Cosmic-Arch69/findevil/blob/main/tests/test_phase4_kernel_session.py), [replay with no model call](https://github.com/Cosmic-Arch69/findevil/blob/main/tests/test_phase7_agent_eval_pack.py)

**[Wraith](https://github.com/Cosmic-Arch69/wraith-py)**: an autonomous penetration-testing agent, for lab ranges I own or am authorized on.

- Design: a planner reads an attack graph, agents run in batches, and a plain-Python evaluator decides what access was really gained.
- Status: work in progress. The test suite is not green, and a target is checked when an agent is spawned, not on each tool call.
- Proof: [planner](https://github.com/Cosmic-Arch69/wraith-py/blob/main/wraith_py/pipeline/planner.py), [evaluator](https://github.com/Cosmic-Arch69/wraith-py/blob/main/wraith_py/pipeline/evaluator.py), [scope guard](https://github.com/Cosmic-Arch69/wraith-py/blob/main/wraith_py/services/scope_guard.py), [known weaknesses](https://github.com/Cosmic-Arch69/wraith-py#security), [test results](https://github.com/Cosmic-Arch69/wraith-py#tests)
- Before it: [wraith](https://github.com/Cosmic-Arch69/wraith), the TypeScript reference implementation. It ran against [my own lab](https://github.com/Cosmic-Arch69/wraith#the-lab), where 21 custom Wazuh rules watched it. That lab is gone and the rules are not in the repo.

### Background

- Security engineer at Heliophage Security LLC, a company of one, since September 2026. Both tools sit under it.
- Junior security engineer at SVS Enterprises, three years and four months.
- MS in Cybersecurity and Networks, University of New Haven. CompTIA Security+.

[Portfolio](https://jaswanthgorantla.dev) · [LinkedIn](https://www.linkedin.com/in/jaswanth-r-gorantla)
