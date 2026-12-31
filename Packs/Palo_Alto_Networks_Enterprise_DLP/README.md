This connector is currently in Preview, providing early access to integrations built for
emerging use cases. Preview content has not yet reached General Availability (GA) quality
standards and differs from standard releases in the following ways:

- **Support:** Assistance is limited; bug fixes are deprioritized compared to GA content and are
  not covered under standard SLAs.
- **Stability:** Functionality has been validated in a limited capacity and may be incomplete.
  Breaking changes may occur without notice (for example, due to underlying API updates).
- **Environment:** Validation in a non-production environment is recommended prior to
  production deployment.

Preview integrations in this pack: **Palo Alto Networks Enterprise DLP**

## Palo Alto Networks Enterprise DLP Content Pack

This content pack enables Cortex XSOAR to integrate with Palo Alto Networks Enterprise DLP. Using this content pack, you can fetch DLP incidents and update DLP incidents with user feedback. This pack includes the **Palo Alto Networks Enterprise DLP** integration and a sample playbook to gather user feedback for a DLP incident using Slack.

### Palo Alto Networks Enterprise DLP Integration

Integrates with the Enterprise DLP service to get details about DLP violations and to update DLP incidents with user feedback.

The integration includes commands to:

- Fetch DLP incidents from every control point the tenant can see, optionally narrowed to specific control points using the *DLP Channels* parameter.
- Fetch DLP reports with data pattern match details.
- Fetch DLP reports with data pattern match details and snippets from the file.
- Get the full details of a single DLP incident by its ID.
- Update a DLP incident with user feedback and approval process.
- Check if the option to exempt the violation should be provided for a given DLP data profile name.
- Get approval for any exemption requests.
- Send a customized Slack bot message to the user to ask for feedback.
- Reset the last run.
