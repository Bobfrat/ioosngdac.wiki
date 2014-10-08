# Data Backup
The Glider DAC v.2 has an automated backup script, run weekly by cron.  The cronjob is run under the "Glider" User.  The backup is stored in a bucket on an Amazon EC2 Instance.  

# Data Recovery
To recover the Glider DAC data, the awscli module must be used.  To install, run:

    pip install awscli

After installing, the awscli must be configured.  Edit the config file located at ~/.aws/config to resemble the example below.

    [default]
    aws_access_key_id = **YOUR PERSONAL AWS ACCESS KEY**
    aws_secret_access_key = **YOUR PERSONAL SECRET AWS ACCESS KEY**
    output = text
    region = us-east-1

Once configured, the restore can be executed by running the following command:

    awscli s3 sync s3://ioosglidersbackupsv2  /location/to/restore

As of right now, the location to restore would be '/', however if the data root directory changes, so would this command.


