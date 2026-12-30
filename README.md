# fair-publish end-to-end test

This repository tests the reusable workflows of
[fair-publish](https://github.com/ballesterosbr/fair-publish) on GitHub, against
the Zenodo sandbox. It is set up as the fair-publish README asks of a project
repository, with two differences. It calls the workflows from the fair-publish
repository itself instead of a copy in an organization, and it installs a pinned
pre-release of the package.

`dmp.json` is an invented plan. Its only person is Josiah Carberry, the
fictitious researcher that ORCID keeps for tests, and its two datasets describe
nothing real.

The policy is not in this repository. The workflows read it from
`.github/policies/fair-policy.yml` in `ballesterosbr/.github`.

## The workflows

- Validate runs when `dmp.json` changes on `main`, and can be run by hand.
- Deposit runs when a release is published. It creates one draft per dataset in
  the Zenodo sandbox, keeps the record each dataset received on the
  `fair-publish-state` branch, and adds the tag `deposited/<tag>` there.
- Publish is run by hand for a release. It publishes each draft that still says
  what was deposited, and adds the tag `published/<tag>` on the same branch once
  all of them are public. A published record cannot be deleted, in the sandbox
  too.

The secret `ZENODO_TOKEN` holds a token for the Zenodo sandbox, not for Zenodo.
This repository is not enabled in the GitHub integration of Zenodo, and must not
be.
