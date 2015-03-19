# Overview

[[ Mailgun | https://mailgun.com/ ]] is an email delivery service that we use to deliver automated emails from [[ Phabricator ]].

# Configuration

## Credentials

Our Mailgun account is owned by admin@projectbuendia.org. The password is stored according to the [[ Managing Credentials ]] process.

## Domains

We only use Mailgun for mail delivery for the Phabricator subdomain [[ p.projectbuendia.org | https://mailgun.com/app/domains/p.projectbuendia.org ]]. Email for projectbuendia.org is handled via Google Apps.

## Phabricator Integration

Mailgun is integrated with Phabricator according to [[ Phabricator's Configuring Outbound Email guide | https://secure.phabricator.com/book/phabricator/article/configuring_outbound_email/ ]].