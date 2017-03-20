#1. Use logger instead of  printing to console

Please switch to logger instead of:
System.out.println("annoying message");
Usage is easy:

<code>
// initialize logger<br>
private Logger logger = LoggerFactory.getLogger(MyClass.class);
logger.info("less annoying message");
</code>