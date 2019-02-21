When a worker first comes online, it must retrieve and store its id by hitting `https://blogspot-comments-master.herokuapp.com/worker/getID`. The ID will be sent plainly in the response.

Next, it should get a batch by hitting `https://blogspot-comments-master.herokuapp.com/worker/getBatch?id=[ID]`
This response will be json-formatted, containing a batch id and a randomKey. Example: {"batchID": "7", "randomKey": "3847"}

Now, the worker should refer to its copy of the domain list, and retrieve the posts and comments for blogs on lines `((id-1)*500)` to `((id*500)-1)` for a file where line count starts at 0.

If the worker comes across any blogs that have more than 450 posts, it should immediately abort collection of that blog and submit the blog as an exclusion. This can be done by hitting `https://blogspot-comments-master.herokuapp.com/worker/submitExclusion?id=[worker id]&batchID=[batch id]&randomKey=[batch randomKey]&exclusion=[excluded blog name (subdomain-only)]`

The deleted and private blog endpoints work similarly to the exclusion endpoint. Deleted blog endpoint: `https://blogspot-comments-master.herokuapp.com/worker/submitDeleted?id=[worker id]&batchID=[batch id]&randomKey=[batch randomKey]&deleted=[deleted blog name (subdomain-only)]` Private blog endpoint: `https://blogspot-comments-master.herokuapp.com/worker/submitPrivate?id=[worker id]&batchID=[batch id]&randomKey=[batch randomKey]&private=[private blog name (subdomain-only)]`

Finally, when the worker is finally done with a batch (and has submitted any necessary exclusions, deletions, or private blogs), it should hit `https://blogspot-comments-master.herokuapp.com/worker/getUploadURL?id=[worker id]&batchID=[batch id]&randomKey=[randomKey]`. This will return a URL to upload the file to via `PUT`. [Note uploads don't function properly at this time.]

Once the file has been uploaded, hit `https://blogspot-comments-master.herokuapp.com/worker/updateStatus?id=[worker id]&batchID=[batch id]&randomKey=[batch randomKey]&status=c`. This will verify the file has been uploaded. (You can use `status=f` to indicate batch failure, returning the batch to the pool.)

Unless otherwise specified above, requests will return either `Success` or `Fail`.