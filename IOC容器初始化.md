# 继承关系

![类图](https://github.com/alanzhang211/learning-note/raw/master/img/spring/ioc-class.png)

## 两种规范
Spring ioc有2中实现，一种BeanFactory接口的简单容器系列,作为容器的顶层规范；一种是ApplicationContext应用上下文，是一种高级的容器系列。从上面的类图中可以发现，ApplicationContext继承于BeanFactory，对BeanFactory进行了扩展，从而可以适配更多场景。

![BeanFactory类图](https://github.com/alanzhang211/learning-note/raw/master/img/spring/BeanFactory-class.png)

## ioc容器初始化

![ioc容器初始化](https://github.com/alanzhang211/learning-note/raw/master/img/spring/ioc-sequence.png)

初始化处理过程，经过bean的加载、解析、注册等过程。

### 加载过程

从上文的类图中可以看到，首先spring通过上下文实现类，记载bean定义的xml文件，如：
```
ApplicationContext applicationContext = new FileSystemXmlApplicationContext(XMLPath);
```
将资源加载委托给具体实现`FileSystemXmlApplicationContext`处理。在构造方法中，`setConfigLocations`设置配置文件信息，`refresh`方法进行容器初始化处理。

```
	public FileSystemXmlApplicationContext(
			String[] configLocations, boolean refresh, @Nullable ApplicationContext parent)
			throws BeansException {
		//委托父类
		super(parent);
		//设置配置信息
		setConfigLocations(configLocations);
		if (refresh) {
			refresh();//启动ioc容器，刷新上下文
		}
	}
```
`refresh`方法属于`AbstractApplicationContext`。包裹了ioc容器初始化的所有操作。

其中，`prepareRefresh`加载系统的一些配置文件，设置Spring容器的启动时间，撤销关闭状态，开启活跃状态；初始化Property资源；验证环境信息。

```
	protected void prepareRefresh() {
		this.startupDate = System.currentTimeMillis();
		this.closed.set(false);
		this.active.set(true);
		if (logger.isInfoEnabled()) {
			logger.info("Refreshing " + this);
		}
		initPropertySources();
		getEnvironment().validateRequiredProperties();
		this.earlyApplicationEvents = new LinkedHashSet<>();
	}
```
接着，`obtainFreshBeanFactory`方法，获取beanFactory实例，默认是`DefaultListableBeanFactory`。

```
	protected ConfigurableListableBeanFactory obtainFreshBeanFactory() {
		refreshBeanFactory();//加载bean工厂
		ConfigurableListableBeanFactory beanFactory = getBeanFactory();
		if (logger.isDebugEnabled()) {
			logger.debug("Bean factory for " + getDisplayName() + ": " + beanFactory);
		}
		return beanFactory;
	}
```
`refreshBeanFactory`,进行bean工厂的刷新，销毁旧的，重新创建，同时，对bean的xml文件进行加载。

```
	protected final void refreshBeanFactory() throws BeansException {
		if (hasBeanFactory()) {//已存在，销毁beanFactory
			destroyBeans();
			closeBeanFactory();
		}
		try {//创建默认beanFactory，通过反射获取实例，放入工厂容器（一个ConcurrentHashMap存储）
			DefaultListableBeanFactory beanFactory = createBeanFactory();
			beanFactory.setSerializationId(getId());//serialized id，存储为WeakReference
			customizeBeanFactory(beanFactory);
			loadBeanDefinitions(beanFactory);//解析xml文件，注册到beanDefinitionMap中
			synchronized (this.beanFactoryMonitor) {
				this.beanFactory = beanFactory;
			}
		}
		catch (IOException ex) {
			throw new ApplicationContextException("I/O error parsing bean definition source for " + getDisplayName(), ex);
		}
	}
```
然后，就进入了本小节的重点：Bean的加载过程。`loadBeanDefinitions`通过创建一个叫做`BeanDefinition`读取器的类`XmlBeanDefinitionReader`来读取xml文件。

```
	protected void loadBeanDefinitions(DefaultListableBeanFactory beanFactory) throws BeansException, IOException {
		// Create a new XmlBeanDefinitionReader for the given BeanFactory.
		XmlBeanDefinitionReader beanDefinitionReader = new XmlBeanDefinitionReader(beanFactory);//创建BeanDefinition读取器

		// Configure the bean definition reader with this context's
		// resource loading environment.
		beanDefinitionReader.setEnvironment(this.getEnvironment());//设置环境
		beanDefinitionReader.setResourceLoader(this);
		beanDefinitionReader.setEntityResolver(new ResourceEntityResolver(this));

		// Allow a subclass to provide custom initialization of the reader,
		// then proceed with actually loading the bean definitions.
		initBeanDefinitionReader(beanDefinitionReader);
		loadBeanDefinitions(beanDefinitionReader);//解析bean的xml配置
	}
```
`initBeanDefinitionReader`初始化一个状态`validating`用来表示是否对xml文件进行验证（符合spring xml配置规范）。

`loadBeanDefinitions(beanDefinitionReader)`就是通过创建的Reader进行加载bean配置文件。

```
	protected void loadBeanDefinitions(XmlBeanDefinitionReader reader) throws BeansException, IOException {
		Resource[] configResources = getConfigResources();
		if (configResources != null) {
			reader.loadBeanDefinitions(configResources);
		}
		String[] configLocations = getConfigLocations();//xml配置文件
		if (configLocations != null) {
			reader.loadBeanDefinitions(configLocations);
		}
	}
```
`reader.loadBeanDefinitions(configLocations)`进入后，然后进入`doLoadBeanDefinitions(inputSource, encodedResource.getResource())`

```
protected int doLoadBeanDefinitions(InputSource inputSource, Resource resource)
			throws BeanDefinitionStoreException {
		try {
		    //转换为Document对象
			Document doc = doLoadDocument(inputSource, resource);
			return registerBeanDefinitions(doc, resource);
		}
        ....
	}
```
最终转换为内存中的`Document`对象，完成xml的载入过程。

### 解析过程
解析，就是将xml按照Spring的Bean语义规范进行解析，转换为容器的内部结构`BeanDefinition`。具体解析过程由`BeanDefinitionDocumentReader`完成。源码如下：

```
	public int registerBeanDefinitions(Document doc, Resource resource) throws BeanDefinitionStoreException {
		BeanDefinitionDocumentReader documentReader = createBeanDefinitionDocumentReader();
		int countBefore = getRegistry().getBeanDefinitionCount();
		documentReader.registerBeanDefinitions(doc, createReaderContext(resource));//具体解析过程
		return getRegistry().getBeanDefinitionCount() - countBefore;
	}
```
进入`documentReader.registerBeanDefinitions(doc, createReaderContext(resource))`

```
	public void registerBeanDefinitions(Document doc, XmlReaderContext readerContext) {
		this.readerContext = readerContext;
		logger.debug("Loading bean definitions");
		Element root = doc.getDocumentElement();
		doRegisterBeanDefinitions(root);
	}
```
首先，先解析为`document`对象，然后在解析为符合Spring Bean规范的`BeanDefiniton`，此过程委派给`DefaultBeanDefinitionDocumentReader`的`processBeanDefinition(ele, delegate)`方法。

```
	private void parseDefaultElement(Element ele, BeanDefinitionParserDelegate delegate) {
		if (delegate.nodeNameEquals(ele, IMPORT_ELEMENT)) {
			importBeanDefinitionResource(ele);
		}
		else if (delegate.nodeNameEquals(ele, ALIAS_ELEMENT)) {
			processAliasRegistration(ele);
		}
		else if (delegate.nodeNameEquals(ele, BEAN_ELEMENT)) {
			processBeanDefinition(ele, delegate);
		}
		else if (delegate.nodeNameEquals(ele, NESTED_BEANS_ELEMENT)) {
			// recurse
			doRegisterBeanDefinitions(ele);
		}
	}
```

然后，这里就是将xml转换为`BeanDefinition`的地方。使用`BeanDefinitionHolder`存储。

```
	protected void processBeanDefinition(Element ele, BeanDefinitionParserDelegate delegate) {
	    //解析第二阶段，解析为BeanDefinition规范
		BeanDefinitionHolder bdHolder = delegate.parseBeanDefinitionElement(ele);
		if (bdHolder != null) {
			bdHolder = delegate.decorateBeanDefinitionIfRequired(ele, bdHolder);
			try {
				// Register the final decorated instance.
				BeanDefinitionReaderUtils.registerBeanDefinition(bdHolder, getReaderContext().getRegistry());
			}
			catch (BeanDefinitionStoreException ex) {
				getReaderContext().error("Failed to register bean definition with name '" +
						bdHolder.getBeanName() + "'", ele, ex);
			}
			// Send registration event.
			getReaderContext().fireComponentRegistered(new BeanComponentDefinition(bdHolder));
		}
	}
```

`BeanDefinitionHolder`结构包括`BeanDefinition`、`beanName`、`aliases`。
```
public class BeanDefinitionHolder implements BeanMetadataElement {
	private final BeanDefinition beanDefinition;
	private final String beanName;
	@Nullable
	private final String[] aliases;
	}
	
```
这样，就将Bean的定义转换为Spring容器的数据结构`BeanDefinition`。接下来就是Bean的注册过程。

### 注册过程
注册，即是将解析到的`BeanDefinition`存储到HashMap中共容器`beanDefinitionMap`中方便使用。这一过程在`DefaultListableBeanFactory`的`registerBeanDefinition`方法中进行。

```
public void registerBeanDefinition(String beanName, BeanDefinition beanDefinition)
			throws BeanDefinitionStoreException {

		Assert.hasText(beanName, "Bean name must not be empty");
		Assert.notNull(beanDefinition, "BeanDefinition must not be null");

		if (beanDefinition instanceof AbstractBeanDefinition) {
			try {
				((AbstractBeanDefinition) beanDefinition).validate();
			}
			catch (BeanDefinitionValidationException ex) {
				throw new BeanDefinitionStoreException(beanDefinition.getResourceDescription(), beanName,
						"Validation of bean definition failed", ex);
			}
		}

		BeanDefinition oldBeanDefinition;

		oldBeanDefinition = this.beanDefinitionMap.get(beanName);
		//是否有同名的bean注册过
		if (oldBeanDefinition != null) {
		    //有同名，并且不允许覆盖，抛出异常
			if (!isAllowBeanDefinitionOverriding()) {
				throw new BeanDefinitionStoreException(beanDefinition.getResourceDescription(), beanName,
						"Cannot register bean definition [" + beanDefinition + "] for bean '" + beanName +
						"': There is already [" + oldBeanDefinition + "] bound.");
			}
			//已有的role等级小于新的
			else if (oldBeanDefinition.getRole() < beanDefinition.getRole()) {
				// e.g. was ROLE_APPLICATION, now overriding with ROLE_SUPPORT or ROLE_INFRASTRUCTURE
				if (this.logger.isWarnEnabled()) {
					this.logger.warn("Overriding user-defined bean definition for bean '" + beanName +
							"' with a framework-generated bean definition: replacing [" +
							oldBeanDefinition + "] with [" + beanDefinition + "]");
				}
			}
			//如果bean定义不同
			else if (!beanDefinition.equals(oldBeanDefinition)) {
				if (this.logger.isInfoEnabled()) {
					this.logger.info("Overriding bean definition for bean '" + beanName +
							"' with a different definition: replacing [" + oldBeanDefinition +
							"] with [" + beanDefinition + "]");
				}
			}
			else {
				if (this.logger.isDebugEnabled()) {
					this.logger.debug("Overriding bean definition for bean '" + beanName +
							"' with an equivalent definition: replacing [" + oldBeanDefinition +
							"] with [" + beanDefinition + "]");
				}
			}
			//更新定义
			this.beanDefinitionMap.put(beanName, beanDefinition);
		}
		//新增
		else {
		    //检测bean是否已经已经开始创建，如果开始，接下来处理并发处理
			if (hasBeanCreationStarted()) {
				//保证数据的一致性，beanDefinitionMap是ConcurrentHashMap存储，但是一个弱一致性的容器，为了安全，使用锁同步。
				synchronized (this.beanDefinitionMap) {
					this.beanDefinitionMap.put(beanName, beanDefinition);
					List<String> updatedDefinitions = new ArrayList<>(this.beanDefinitionNames.size() + 1);
					updatedDefinitions.addAll(this.beanDefinitionNames);
					updatedDefinitions.add(beanName);
					this.beanDefinitionNames = updatedDefinitions;
					if (this.manualSingletonNames.contains(beanName)) {
						Set<String> updatedSingletons = new LinkedHashSet<>(this.manualSingletonNames);
						updatedSingletons.remove(beanName);
						this.manualSingletonNames = updatedSingletons;
					}
				}
			}
			else {
				// Still in startup registration phase
				this.beanDefinitionMap.put(beanName, beanDefinition);
				this.beanDefinitionNames.add(beanName);
				this.manualSingletonNames.remove(beanName);
			}
			this.frozenBeanDefinitionNames = null;
		}

		if (oldBeanDefinition != null || containsSingleton(beanName)) {
			resetBeanDefinition(beanName);
		}
	}
```
这样，bean的注册就完成了。信息存储在`beanDefinitionMap`中，方便容器建立依赖反转。