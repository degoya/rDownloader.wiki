# Object storage

Object storage keeps files in the cloud in so-called buckets. rDownloader can download from it and upload
finished packages to it, with these services:

- **Amazon S3 and compatible services**, such as MinIO, Ceph, Garage, Wasabi, Backblaze B2 and Cloudflare R2
- **Azure Blob Storage**, where a bucket is called a container
- **Google Cloud Storage**

## Download a file from a bucket

1. Open **Settings → FTP, SFTP, WebDAV & S3 → S3** and create a [profile](#profiles) under *Object storage*.
   It holds the address and the sign-in.
2. Click **Test**. This works only if the profile names a **Bucket** or **Container**. Without one you see an
   error, but the profile can still be used.
3. Paste a link such as `s3://bucket/folder/file.zip` into the [LinkGrabber](linkgrabber).

## Downloading

| Link | What it does |
| --- | --- |
| `s3://bucket/key`, `az://container/blob`, `gs://bucket/object` | Downloads one file |
| `s3://bucket/prefix/` | Shows everything in the folder, so that you can choose |
| `s3://profile@bucket/key` | Uses the profile with this name or ID |

The second and third form work with `az://` and `gs://` too.

If the link names no profile, rDownloader takes the profile for this bucket. If there is none, it takes the
only enabled profile of the service without a fixed bucket. If none or several fit, the link is refused and a
message tells you why. A profile for another bucket is not used, even if you name it.

Names a service would refuse are refused at once, for example an IP address, a port, or a path with `.`, `..`
or empty parts.

- **If the file changed on the server**, a download that was interrupted does not go on: *The object changed on
  the server; the partial download was kept*. So old and new data are never mixed. A change of only its
  description does not matter.
- **If the connection breaks**, what arrived is saved. The next attempt goes on there if the service confirms that the
  file is the same, or if a checksum is known. Otherwise the download starts from zero by itself.
- **Pause** and **Cancel** act at once, also while the service does not answer.
- **If the service asks you to slow down** or a quota is used up, the download is tried again later. The
  message is *The object storage throttles the requests or the quota is exhausted; it is tried again later*.

## Profiles

Choose the **Service** first. The form then shows only the fields you need.

| Field | Service | What to enter |
| --- | --- | --- |
| **Name** | all | Your name for the profile |
| **Storage account** | Azure | The name of the account, 3 to 24 lowercase letters and digits |
| **Endpoint** | all | Empty for the service's own address. Otherwise the address of your server |
| **Region** | S3 | Needed for AWS. Many compatible services accept anything, or `us-east-1` |
| **Bucket** / **Container** | all | Optional. The profile is then only for this one |
| **Addressing** | S3 | *Automatic* is usually right |
| **Credentials** | all | How to sign in, see [Credentials](#credentials) |
| **Send checksums with uploads** | S3 | Leave it on. Switch it off only if a compatible service refuses it |

A profile can be switched off without deleting it. Names are checked when you save.

- **Endpoint**: the addresses of the services are AWS S3 in your region, `<account>.blob.core.windows.net` and
  `storage.googleapis.com`. Enter your own for a compatible service, another Azure cloud or a test server.
  `http://` works only for a local address that you type that way.
- **Addressing**: *Automatic* puts the bucket into the host name at AWS and into the path with your own
  endpoint. *Path style* and *Virtual-host style* fix one of the two.
- **Checksums**: each part carries a SHA-256 checksum that the service checks.
- **Certificates** are always checked. Your own certificate authority and the proxy under **Settings → Network →
  Proxies & TLS** apply here too.

### Credentials

Everything secret is stored encrypted and never shown again. Leave the field empty when you edit a profile to
keep it. A profile without the secret it needs is marked *No secret stored*.

If you are unsure, choose **Stored keys**.

| Kind | Amazon S3 | Azure | Google Cloud |
| --- | --- | --- | --- |
| **Stored keys** | Access key ID and secret access key, with a session token for temporary ones | The access key of the storage account | The content of the JSON key file of a service account |
| **Shared access signature (SAS)** | – | A SAS token or the whole SAS address | – |
| **This machine's environment** | Variables, web identity, ECS/EKS or EC2 | Service principal, workload identity or managed identity | Application default credentials or the metadata server |
| **Anonymous (public bucket)** | Only for public buckets | Only for public containers | Only for public buckets |

- **This machine's environment** uses the sign-in of the computer rDownloader runs on. Nothing is stored in
  rDownloader. Azure reads `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET` and `AZURE_TENANT_ID`. Google reads
  `GOOGLE_APPLICATION_CREDENTIALS` or uses `gcloud auth application-default login`.
- When a SAS token expires, enter a new one. Downloads that had started go on where they stopped.
- With a Google key file, requests always go to the endpoint of the profile, whatever the file says.

> **Send this machine's credentials to the endpoint** is needed if you use *This machine's environment* with an
> endpoint of your own. The sign-in of your computer then goes to that address. Switch it on only for a service
> you run yourself or trust. Without it, the profile cannot be saved or used.

**A stored secret stays with its address.** If you change the endpoint or the Azure storage account, you have to
enter the secret again.

If a service sends rDownloader to another address, it does not follow: *The object storage answered with a
redirect*. Enter the new address as the **Endpoint**.

## Uploading finished packages

> **With the upload mode Move, the files on your computer are deleted after the upload.** *Copy* keeps them. In some
> cases [Move only copies](post-processing-reference#when-move-only-copies).

The credentials must allow **listing the bucket**. rDownloader looks up which folder names are taken. Without this right,
nothing is uploaded, and the step says so.

1. Open **Settings → Post-processing → Scripts & upload**.
2. Switch on **Upload to rclone remote**. This switch is needed for object storage too.
3. Click your profile beside **Use an object storage profile**.
4. Choose the **Upload mode**: *Copy (keep local files)* or *Move (delete local files)*.

You can also set the target for a single category. See [Post-processing](post-processing#upload).

You can write the target by hand too:

```text
object-storage:<profile-id>/<bucket>/<prefix>
```

At Azure, the container takes the place of the bucket. If the profile is only for one bucket, name that one, or
write just `object-storage:<profile-id>`. A target that does not fit is refused when you save.

- Each package gets its own folder. Its subfolders are kept, also the [folder per
  archive](post-processing#a-folder-per-archive): `Film/film.mkv` becomes `<prefix>/<package>/Film/film.mkv`.
  Symbolic links are not followed.
- If the name of the folder is taken, the package goes into [`Name
  (2)`](post-processing-reference#the-folder-at-the-destination). A repeated upload uses the same folder again.
- **Move** deletes a file on your computer only after the service has confirmed its full size. Folders that
  become empty are removed too.
- Files over 16 MiB go up in parts. After an interruption, the upload goes on with the next part. If Azure has
  thrown the parts away meanwhile, the file starts again by itself.
- If the file on your computer changed, its upload starts again.
- An upload that nobody continued for a week is cancelled at the next start.
- The [upload limit](bandwidth-and-power#uploads) applies, also when the profile changes during the upload.
- If the upload fails, the package fails.

## Switching it off

Object storage belongs to **Settings → Services → Remote file transfer**, together with FTP, SFTP and WebDAV.
When it is off, new links are refused and queued downloads move to *Blocked*.

## Related pages

- [FTP, SFTP and WebDAV](remote-transfers)
- [Post-processing](post-processing)
- [The LinkGrabber](linkgrabber)
- [Security and privacy](security-and-privacy)
