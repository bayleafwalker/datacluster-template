# Plan

As of 25 December 2026. This is the owner plan for this template's part of row EE-22g in the
[estate evolution plan](https://github.com/bayleafwalker/agentops/blob/main/docs/plans/agentops/2026-10-17-estate-evolution-plan.md): name who the
template is for, and prove one reproducible use.

## Where it stands

- The template is for a small Talos cluster on Hetzner with a data platform on top.
- The README names Talos v1.11.5 and Kubernetes v1.34.1. `terraform-v2/STATUS.md` described an
  older cluster as operational. It is now marked as history.
- The repository has no CI, and no use of the template from a clean copy has been recorded.

## Next step

From a fresh copy with placeholder values, and without creating any server, run
`terraform validate` on `terraform-v2` and build the Flux tree. Fix what fails, then put the same
commands in a CI workflow.

It is done when that workflow passes on main. Creating a real cluster costs money and is a separate
decision.
