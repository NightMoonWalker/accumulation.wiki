java执行多线程的一种方式，使用java的ExecutorService类来执行。

1. 创建一个固定大小的线程池
    
   ExecutorService es = Executors.newFixedThreadPool(pool_num);

2. 然后使用ExecutorService来执行单个任务

   ` <T> Future<T> submit(Callable<T> var1);`
   
   `<T> Future<T> submit(Runnable var1, T var2);`

   `Future<?> submit(Runnable var1);`

***

   eg:

   public class KafkaProducerThread implements Runnable{

    private static final Logger LOG= Logger.getLogger(KafkaProducerThread.class);

    private static KafkaProducer<String , String> producer = null;
    private ProducerRecord<String,  String> record = null;

    public KafkaProducerThread(KafkaProducer<String, String> producer, ProducerRecord<String, String> record) {
        this.producer = producer;
        this.record = record;
    }

    @Override
    public void run() {
        producer.send(record, new Callback() {
            @Override
            public void onCompletion(RecordMetadata recordMetadata, Exception e) {

            }
        });
    }

    public static void main(String[] args) {
        ProducerRecord<String, String> record = null;
        StockQuotationinfo quotationinfo = null;
        ExecutorService executorService = Executors.newFixedThreadPool(10);
        Properties properties = QuotationProducer.initConfig();
        producer = new KafkaProducer<String,String>(properties);
        executorService.submit(new KafkaProducerThread(producer,record));
    }
}


***
