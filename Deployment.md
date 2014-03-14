## Deployment to HomeBrew

To deploy the tools to [HomeBrew](http://homebrew.com) I use the following sequence to build and deploy the binary:

    xbuild /property:Configuration=Release
    make clean
    make dist
    aws s3 cp <.gz-file> --profile jamoki --acl public-read

The I update the [csharptools](https://gist.github.com/jlyonsmith/8495038#file-csharptools-rb) Gist with the updated SHA1 hash from the `make dist` step.  Also, check to see if the S3 bucket download location changed by using:

    curl <s3-download-url>