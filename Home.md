## upload file or image
### connect-multiparty
`
import multipart from 'connect-multiparty';
let multipartMiddleware = multipart();
router.post('/merchant/sendExpressBatch', multipartMiddleware,sendExpressBatch);
function sendExpressBatch = (req, res) => {
   console.log(req.files)
}
 `
/**{ file: 
   { fieldName: 'file',
     originalFilename: '20761cf78c09af52f42b575b4c9f788e.jpg',
     path: '/var/folders/81/1scz1tx12d96jyl4260q1gjw0000gn/T/4VL4SbsUgr9ao4vWsGpthYDe.jpg',
     headers: 
      { 'content-disposition': 'form-data; name="file"; filename="20761cf78c09af52f42b575b4c9f788e.jpg"',
        'content-type': 'image/jpeg' },
     size: 24754,
     name: '20761cf78c09af52f42b575b4c9f788e.jpg',
     type: 'image/jpeg' } } */
path 临时存储路径， 使用完后，fs.unlink(path)删除文件
### formidable 上传文件到七牛
`exports.upload = (req, res) => {
    let form = new formidable.IncomingForm();
    form.uploadDir = config.uploadDir;
    form.keepExtensions = true;
    form.parse(req, function(err, fields, files) {
        if(files.file.size > maxFieldsSize) {
            return  res.status(403).json({errorCode: '99999', message: '上传文件过大'});
        } else if (err) {
            res.status(403).json({errorCode: '99999', message: '上传文件失败'});
            return;
        } else {
            let extName = '';  //后缀名
            switch (files.file.type) {
                case 'image/pjpeg':
                    extName = 'jpg';
                    break;
                case 'image/jpeg':
                    extName = 'jpg';
                    break;
                case 'image/png':
                    extName = 'png';
                    break;
                case 'image/x-png':
                    extName = 'png';
                    break;
            }

            if(extName.length == 0){
                log.error('只支持png和jpg格式图片');
                res.status(403).json({errorCode: '99999', message: '只支持png和jpg格式图片'});
                return;
            }

            let avatarName = (new Date()).getTime() + '.' + extName;
            let newPath = form.uploadDir + avatarName;
            fs.renameSync(files.file.path, newPath);

            qiniu.uploadFile(avatarName, newPath, function (err, data) {//自己写的上传文件七牛的方法
                fs.unlink(newPath);
                if(data !== null) {
                    return res.status(200).json({url: data});
                } else {
                    log.info('上传文件失败');
                    res.status(403).json({errorCode: '99999', message: '上传文件失败'});
                }
            })
        }
    });
};
`
