# 1. Use logger instead of  printing to console

Please switch to logger instead of:

<code>System.out.println("annoying message");</code>

Usage is easy:

<code>
// initialize logger

private Logger logger = LoggerFactory.getLogger(MyClass.class);

logger.info("less annoying message");
</code>