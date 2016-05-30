## 导出数据到excel
`/order list 导出数据
exports.exportData = (req, res) => {
    let param =url.parse(req.url, true).query;
    let selectParam = ['orderNo', 'beginTime', 'endTime', 'mobile', 'name', 'status'];
    let projectId = param.projectId;
    if(projectId === undefined || projectId === '' || projectId === null) {
        return  res.status(400).json({errorCode:'99999', errorMsg: '产品ID不能为空'});
    } else {
        if(param.status === undefined) {
            param.status = 0;
        }
        crowdfunding.adminService.getOrderList(param).then(function (response) {
            let fileName = 'data.xls';
            res.set({
                'Content-Type': 'application/vnd.ms-excel',
                'Content-Disposition':  'attachment;filename='+encodeURIComponent(fileName) ,
                'Pragma':'no-cache',
                'Expires': 0
            });
            let arr =[];
            arr.push({orderNo: '订单号',receiverName:'收货人', projectItemName:'回报', priceNumber: '单价/数量',amount:'总金额', payTime:'下单时间', status: '订单状态'});
            response.map(r=> {
                arr.push({orderNo:r.orderNo,receiverName: r.receiverName, projectItemName: r.projectItemName,
                    priceNumber: r.projectAmount+'/'+r.projectItemNumber,amount: r.payAmount,
                    payTime:  moment(r.payTime).format('YYYY-MM-DD HH:mm:ss'), status: SINGLE_ORDER_STATUS[r.status]})
            });
            let content ='';
            for(let i =0; i< arr.length; i++) {
                content += arr[i]['orderNo'];
                content += '\t';
                content += arr[i]['receiverName'];
                content += '\t';
                content += arr[i]['projectItemName'];
                content += '\t';
                content += arr[i]['priceNumber'];
                content += '\t';
                content += arr[i]['status'];
                content += '\t';
                content += arr[i]['payTime'];
                content += '\t';
                content += arr[i]['amount'];
                content += '\t';
                content += '\t\n';
            }
            let buffer = new Buffer(content);
            let str = iconv.encode(buffer,'gb2312');
            res.send(str);
        } ,function (err) {
            res.status(400).json(err);
        });
    }
};`
