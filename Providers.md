# Providers

While rubber has its roots in AWS, it can support multiple providers for various cloud services.  This page lists each of the supported providers.

## Computing

A computing provider corresponds to a server that you deploy your application to.  E.g., EC2 is Amazon's computing provider, part of the larger AWS suite of services.

Currently the same computing provider must be used for all nodes in a cluster.  However, you can use different providers in different clusters.  One way to achieve this is with environment overrides in your configuration.  For example:

```
# config/rubber/rubber.yml

cloud_provider: aws
```

```
# config/rubber/rubber-staging-env.yml

cloud_provider: digital_ocean
```

This will use EC2 by default for all environments, except the `staging` environment, where DigitalOcean will be used instead.

NB: While we try to maintain a common configuration for each provider, the values are going to be provider specific.  E.g., `image_type` can be use with both `aws` and `digital_ocean`, but Amazon and DigitalOcean have their own image types with their own unique identifiers.  You may need to consult the API documentation for the provider you'd like to use to see the domain of acceptable values.

### EC2

[EC2](http://aws.amazon.com/ec2/) is the cloud computing portion of Amazon's AWS suite of services.  It's enabled by using:

`cloud_provider: aws`

Its required configuration is:

```
cloud_providers:
  aws:
    access_key: "YOUR_AWS_ACCESS_KEY"
    secret_access_key: "YOUR_AWS_SECRET_ACCESS_KEY"
    account: 123456789
    key_name: your_ssh_keypair_name
    key_file: "#{Dir[(File.expand_path('~') rescue '/root') + '/.ec2_your_app/*' + cloud_providers.aws.key_name + '.pem'].first}"
    pk_file: "#{Dir[(File.expand_path('~') rescue '/root') + '/.ec2_your_app/pk-*'].first}"
    cert_file: "#{Dir[(File.expand_path('~') rescue '/root') + '/.ec2_your_app/cert-*'].first}"
```

The EC2 provider has optional configuration items as well, each of which may be overridden on a per-host basis, including region, availability_zone, image_type, and image_id.  Please see the [sample rubber.yml](https://github.com/rubber/rubber/blob/master/templates/base/config/rubber/rubber.yml#L43) for an annotated list of example attributes.

### Digital Ocean

[DigitalOcean](https://www.digitalocean.com/) is a cloud computing provider that uses SSD-backed instances and offers a wide arrange of server configuration types.  It does not offer a full suite of services like AWS, but it can be substantially cheaper and faster than EC2 for certain server loads.

It's enabled by using:

`cloud_provider: digital_ocean`

Its required configuration is:

```
cloud_providers:
  digital_ocean:
    client_key: your_digital_ocean_client_key
    api_key: your_digital_ocean_api_key
    key_name: your_ssh_key_name
    key_dir: "#{(File.expand_path('~') rescue '/root') + '/.ec2_your_app' }"
    key_file: "#{Dir[key_dir + '/*' + key_name].first}"
```

NB: You do not need to have your SSH key created in Digital Ocean first.  Part of the server creation process on rubber's end is to create the key if necessary.  Although if you do have the key already created in your account, that's fine too.  In both cases you do need to have the private and public key files stored on your local machine so rubber can access them.

The DigitalOcean provider has optional configuration items as well, each of which may be overridden on a per-host basis, including region, image_type, and image_id.  If you're coming from EC2, note that there is currently no equivalent to availability_zone for DigitalOcean: each region is its own data center.  Please see the [sample rubber.yml](https://github.com/rubber/rubber/blob/master/templates/base/config/rubber/rubber.yml#L102) for an annotated list of example attributes.

## Storage

### S3

## DNS

### Route 53

### Zerigo