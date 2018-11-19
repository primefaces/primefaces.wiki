# More secure file upload

## Introduction

PrimeFaces provides an easy to use `fileUpload` [component](http://primefaces.org/showcase/ui/file/upload/basic.xhtml). 

File uploads per se introduce some security risks, for best practices you should consult OWASP's recommendations: https://www.owasp.org/index.php/Unrestricted_File_Upload

## Measures

Here are some measures that can be taken into account when using PrimeFaces's `fileUpload` component:
1. Consider **limiting the size** of uploaded files. As of PrimeFaces 6.2 this will be double-checked at server side as well: `p:fileUpload sizeLimit="1024"`. See https://github.com/primefaces/primefaces/issues/3290.
2. Consider **restricting file names** of uploaded files. As of PrimeFaces 6.3 this will be double-checked at server side as well: `p:fileUpload allowTypes="/(\.|\/)(gif|jpe?g|png)$/"`. See https://github.com/primefaces/primefaces/issues/2791.
3. Consider **enabling content type validation**. This feature has been introduced with PrimeFaces 6.3 and can be used by combining the `accept` and `validateContentType` attributes: `p:fileUpload accept="image/*" validateContentType="true"`. For reliable content type validation we recommend to use Apache Tika, which will be picked up automatically if available in classpath. See https://github.com/primefaces/primefaces/issues/4244.

## Outlook

To further improve `fileUpload`'s security we are currently discussing if we should implement automatic virus checking, see https://github.com/primefaces/primefaces/issues/4256. If you like this idea, please vote up and feel free to bring in your own ideas as well.

Edit: A pull request has already been created: https://github.com/primefaces/primefaces/pull/4259
