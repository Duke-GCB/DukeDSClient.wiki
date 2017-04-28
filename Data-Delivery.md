As part of an initiative to promote good data stewardship practices for data providers and their customers, DukeDSClient integrates with a web service to facilitate data delivery through Duke Data Service.

We've designed a data delivery workflow to streamline the following activities:

1. After uploading a dataset to DukeDS as a project, providers can share it in read-only mode with a recipient (`ddsclient share`). For a core facility, the recipient will be a customer.
2. Recipients receive an email notification of the share, and can reply with feedback
3. Upon finalization of the data set, providers can initiate delivery of the uploaded project to a recipient (`ddsclient deliver`). By default, this will deliver a copy of the project, and the provider will retain their copy.
4. Recipients receive an email notification that the project is ready for delivery, and are directed to a website to accept or decline
5. Upon acceptance, ownership of the project (or by default, a copy of the project) is transferred to the recipient. Upon decline, the user must provide a reason, and no ownership transfer takes place. In either case, email notifications are sent to the provider.
6. Notification messages and user actions are recorded in a database.

These operations are driven by the data provider using the DukeDSClient command-line tool, but trigger email notifications through the [D4S2 web service](https://d4s2.gcb.duke.edu).

**Data delivery is currently in pilot phase.** Please contact [gcb-help@duke.edu](mailto:gcb-help@duke.edu) for more information.

## Command-line modes

DukeDSClient can share and transfer projects to other DukeDS users by using the `share` and `deliver` modes.

- `ddsclient share -p <Project Name> --user <NetID>`: Gives a user read-only access to a project, and emails them a notification
- `ddsclient deliver -p <Project Name> --user <NetID>`: By default, copies a project, then initiates transfer of the copy to the user. User receives an email with a link to accept or decline the transfer. When the user accepts, ownership of the project (by default a copy) is transferred to the user.

If delivering a project as a copy, it is up to the provider to archive (delete) their retained copy of the project if and when appropriate.  

## Email templates

### Setup

`share` and `deliver` both trigger notification emails from our system. We use a simple template system so that providers of data can customize the message and signature in these emails.

Prior to sharing or delivering data with ddsclient, you **must have a set of email templates registered**. Contact [gcb-help@duke.edu](mailto:gcb-help@duke.edu) for more information

### Customization

Email templates use the [jinja](http://jinja.pocoo.org/) templating system, which allows simple variable substitution for data like the project's name and URL, but also flexible conditionals. The following templates are available for use in email templates:

| Variable Name | Description |
| ------------- | ------------|
| `project_name` | Name of the project in Duke Data Service |
| `recipient_name` | Full name of the user receiving the share or delivery | 
| `recipient_email` | Email address of the user receiving the share or delivery |
| `sender_email` | Email address of the user sending the share or delivery |
| `sender_name` | Full name of the user sending the share or delivery |
| `project_url` | URL of the project in Duke Data Service Web Portal |
| `accept_url` | URL where recipient can accept or decline project transfer (**delivery only**)
| `process_type` | State of the delivery (e.g. "accept" or "decline", **delivery status only**)
| `message` | Reason given by recipient if delivery was declined (**delivery status only**)
| `user_message` | Additional information supplied by the sender when creating the share or delivery (see below) |

### User Message

Email templates are designed to provide a consistent way to communicate with users, so most of the fields and text will be based on the common details above. In many cases though, it's common to add a note about a particular data set or delivery. To do this, we've added the `user_message` variable. It can be included in the email template, and provided by DukeDSClient when sharing or delivering.

Example email template:

```
Hello {{ recipient_name }},

You have been granted access to '{{ project_name }}'. This project can be viewed at {{ project_url }}.

{% if user_message %}
{{ sender_name }} also wanted to inform you that:
{{ user_message }}
{% endif %}

Regards,
{{ sender_name }}
{{ sender_email }}
 
```

Example command. The user message can be read from a text file, or interactively as shown below:

```
$ ddsclient share -p mouse --user msmith --msg-file -
Enter message and press CTRL-d when done:
We were unable to analyze sample 412, so it is not included in these results.
Sharing project.
...
```

Resulting share email:

```
Hello Mary Smith,

You have been granted access to 'Project ABC'. This project can be viewed at https://dataservice.duke.edu/#/project/faba-c3-de

Fred Jones also wanted to inform you that:
We were unable to analyze sample 412, so it is not included in these results.

Regards,
Fred Jones
fjones@example.edu
 
```

## Client configuration

Share and deliver require a valid config file, as described in [Agent User Keys (setup)](Agent-User-Keys-(setup))

Share and delivery use the email address associated with the user for notifications. So, if you deliver data from your NetID, the notification email will come from your email address and the acceptance notices will be sent there as well.

If you wish to use a **service account**, you must login to Duke Data Service with that account and download its keys.

## Sharing a project

Sharing is intended as the first step in a data delivery workflow. As the owner, you maintain ownership of the data, but grant (read-only) access to it. The project to be shared is identified by its name; project names can be listed using `ddsclient list`.

To share a project:

```
ddsclient share -p <Project Name> --user <username>
```

or

```
ddsclient share -p <Project Name> --email <email.address@domain.com>
```

*Specifying recipient by username (NetID for Duke users)  is recommended, as sharing by email address will fail if the recipient has never logged into Duke Data Service.*

When sharing a project, the recipient will be assigned the **file_downloader** role. To specify a different role, use the `--auth_role` flag. Roles can be listed with `ddsclient list_auth_roles`.

## Delivering a project

After sharing and reviewing the project, the owner can deliver it to the customer. Delivery removes access given by `share`, copies the project, and notifies the customer that the copy is waiting for their action.

To deliver a project:

```
ddsclient deliver -p <Project Name> --user <username>
```

or

```
ddsclient deliver -p <Project Name> --email <email.address@domain.com>
```

*Specifying recipient by username (NetID for Duke users) is recommended, as sharing by email address will fail if the recipient has never logged into Duke Data Service.*

### Customizing delivery

`ddsclient deliver` will copy the project before transferring. To do so, it downloads it entirely to local disk, and then uploads that to a new project. This lets the provider keep the original, but can be disabled with the `--skip_copy_project` argument:

```
ddsclient deliver -p project1 --user abc12 --skip_copy_project
```

To filter files and directories when making the copy (e.g. to suppress a `raw` directory), you can use the `--exclude` or `--include` options:

```
ddsclient deliver -p project1 --user abc12 --exclude raw
ddsclient deliver -p project1 --user abc12 --include results
```