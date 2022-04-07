# Introduction

Email sending is executed using [nodemailer](https://nodemailer.com/about/).

Nodemailer library allows to connect to different email engines, using same API.

Email in OORT is accessible through a REST API ( under src/routes/email ).


# Routes

3 different routes exist at the moment. They are meant to be used in sequence.

## Preview

This first route is used to get the email, without sending it. It builds the template, from the request parameters, and sends that back, so the front-end can display it in a preview email modal.

It is possible to attach new files in the preview email modal. In such case, the second route will be called by the front-end.

## Files

This route gets a list of files, or a single file as parameter, and saves them locally. The idea is to generate a unique folder, that the third route execution would call, to get the files to attach.

Folder is generate like that:
```javascript
fs.mkdir(`files/${folderName}`, { recursive: true }, (err) => {
 if (err) {
  reject(err);
 } else {
  resolve(null);
 }
});
```

Each file of the request is then saved in the new folder:
```javascript
fs.writeFile(`files/${folderName}/${file.name}`, file.data, (err) => {
 if (err) {
  reject(err);
 } else {
  console.log(`Stored file ${file.name}`);
  resolve(null);
 }
});
```

The id of that folder ( not including the full path ), is sent back, so the front-end can use it to indicate to the third route what files should be attached to the email.


## Send
This route will send the email, using the template parameters, and nodemailer.

Nodemailer is configured, creating a nodemailer transporter:
```javascript
const transporter = nodemailer.createTransport(TRANSPORT_OPTIONS);
```

In case some files should be attached, the execution of the route will retrieve them, checking files saved locally, and then including them in the nodemailer parameters. The folder is deleted to save storage:

```javascript
fs.readdir(`files/${req.body.files}`, async (err, files) => {
  if (err) {
    reject(err);
  }
  for (const file of files) {
    await new Promise((resolve2, reject2) => {
      fs.readFile(`files/${req.body.files}/${file}`, (err2, data) => {
        if (err2) {
          reject2(err2);
        }
        email.attachments.push({
          filename: file,
          content: data,
        });
        resolve2(null);
      });
    });
  }
  await new Promise((resolve2, reject2) => {
    fs.rm(`files/${req.body.files}`, { recursive: true }, (err2) => {
      if (err2) {
        reject2(err2);
      }
      resolve2(null);
    });
  });
  resolve(null);
});
```