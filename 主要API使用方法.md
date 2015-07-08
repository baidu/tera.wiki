新建client，tera.flag 为对应配置文件

    tera::ErrorCode error_code;
    tera::Client* client = tera::Client::NewClient("./tera.flag", &error_code);

create 名为 hello 的表格，包含一个LG：lg_1，lg_1 中有一个CF：cf_11
lg_1 设置为无压缩、flash存储、block大小为 8K

    tera::TableDescriptor table_desc("hello");
    tera::LocalityGroupDescriptor* lg_desc = table_desc.AddLocalityGroup(“lg_1”);
    lg_desc->SetCompress(tera::kNoneCompress);
    lg_desc->SetStore(tera::kInFlash);
    lg_desc->SetBlockSize(8);
    tera::ColumnFamilyDescriptor* cf_t = table_desc->AddColumnFamily("cf_11", "lg_1");
    client->CreateTable(table_desc, &error_code)

disable / enable / delete 表格

    client->DisableTable("hello", &error_code);
    client->EnableTable("hello", &error_code);
    client->DeleteTable("hello", &error_code);

获取表格描述符

    tera::TableDescriptor* hello_desc = client->GetTableDescriptor("hello", &error_code);
    ...
    delete hello_desc;    // 注意清理内存

获取表格状态（exist \ enable \ empty)

    if (client->IsTableExist("hello", &error_code)) {
            ...
    }
    if (client->IsTableEnable("hello", &error_code)) {
            ...
    }
    if (client->IsTableEmpty("hello", &error_code)) {
            ...
    }

获取表格 schema、tablet 信息

    tera::TableInfo table_info = {NULL, ""};
    std::vector<tera::TabletInfo> tablet_list;
    client->List("hello", &table_info, &tablet_list, &error_code);

打开表格

    tera::Table* table =  client->OpenTable("hello", &error_code);

同步单条写入数据（简单，性能较低）

    table->Put("rowkey1", "columnfamily1", "qualifier1", "value11", &error_code);

同步单条读出数据（简单，性能较低）

    std::string value;
    table->Get(“rowkey1”, “columnfamily1”, “qualifier1”, &value, &error_code);

RowMutation 方式写入数据（性能高，支持异步）

    tera::RowMutation* mutation = table->NewRowMutation("rowkey2");
    mutation->Put("family21", "qualifier21", "value21");
    mutation->Put("family22", "qualifier22", "value22");
    ...
    mutation->SetCallBack(CallBack);    // 若不设定回调，则为同步写入
    table->ApplyMutation(mutation);
    ...
    delete mutation;    // 注意回收内存，若异步，可在回调中回收

RowReader 方式读取数据（性能高，支持异步）

    tera::RowReader* reader = table->NewRowReader(“rowkey2”);
    reader->AddColumn("family21", "qualifier21");
    reader->AddColumnFamily("family22");
    ...
    reader->SetCallBack(BatchGetCallBack);    //若不设定回调，则为同步读取
    table->Get(reader);
    ...
    delete reader;    // 注意回收内存，若异步，可在回调中回收

删除数据（RowMutation实现）

    tera::RowMutation* mutation = table->NewRowMutation("rowkey2");
    mutation->DeleteFamily("family21");    
    mutation->DeleteColumns("family22", "qualifier22");
    ...
    mutation->SetCallBack(CallBack);    // 若不设定回调，则为同步删除
    table->ApplyMutation(mutation);
    ...
    delete mutation;    // 注意回收内存，若异步，可在回调中回收
    
SCAN 数据（闭开区间 scan）

    tera::ScanDescriptor desc(“rowkey1”);    // scan 开始KEY，为空，则从表头开始scan
    desc.SetEnd("rowkey2");     // scan 结束KEY，为空，则至表尾
    desc->AddColumnFamily("family21");
    desc->AddColumn("family22", "qualifier22");
    ...
    tera::ResultStream* result_stream = table->Scan(desc, &error_code);
    while (!result_stream->Done()) {
            ...
            result_stream->Next();
    }