# Introduction
JavaServer Faces (JSF) is an industry standard and a framework for building component-based user interfaces for web applications. 

## Advantages
* JavaServer Faces architecture makes it easy for the developers to use. In JavaServer Faces technology, user interfaces can be created easily with its built-in UI component library, which handles most of the complexities of user interface management.
* Offers a clean separation between behavior and presentation.
* Provides a rich architecture for managing component state, processing component data, validating user input, and handling events.
* Robust event handling mechanism.
* Events easily tied to server-side code.
* Render kit support for different clients
* Component-level control over statefulness
* Highly 'pluggable' - components, view handler, etc
* JSF also supports internationalization and accessibility
* Offers multiple, standardized vendor implementations

## Managed Bean
JavaBean objects managed by a JSF implementation are called managed beans. A managed bean describes how a bean is created and managed. It has nothing to do with the bean's functionalities.

## Bean Scopes in JSF
* **Request Scope**: The request scope is short-lived. It starts when an HTTP request is submitted and ends when the response is sent back to the client.
* **Session Scope**: The session scope persists from the time that a session is established until session termination.
* **Application Scope**: The application scope persists for the entire duration of the web application. This scope is shared among all the requests and sessions.

## Declaring the managed beans in the faces-config.xml file
```xml
<managed-bean>
	 <managed-bean-name>login</managed-bean-name>
	 <managed-bean-class>com.developersBookJsf.loginBean</managed-bean-class>
	 <managed-bean-scope>request</managed-bean-scope>
  </managed-bean>
```

## Declare the page navigation (navigation rules) in faces-config.xml file
```xml
<naviagation-rule>
    <from-view-id>/index.jsp</from-view-id>
    <navigation-case>
	 <from-outcome>login</from-outcome>
	 <to-view-id>/welcome.jsp</to-view-id>
    </navigation-case>
  </naviagation-rule>
```

## 6 phases of the JSF application lifecycle
1. **Restore View** :   A request comes through the FacesServlet controller. The controller examines the request and extracts the view ID, which is determined by the name of the JSP page.  
2. **Apply request values**:   The purpose of the apply request values phase is for each component to retrieve its current state. The components must first be retrieved or created from the FacesContext object, followed by their values.  
3. **Process validations**:   In this phase, each component will have its values validated against the application's validation rules.  
4. **Update model values**:   In this phase JSF updates the actual values of the server-side model ,by updating the properties of your backing beans.  
5. **Invoke application**:   In this phase the JSF controller invokes the application to handle Form submissions.  
6. **Render response**:   In this phase JSF displays the view with all of its components in their current state.  

### Q -> Is it possible to have more than one Faces Configuration file?  

We need to define this in web.xml -  
```xml
<context-param>
		<param-name>javax.faces.CONFIG_FILES</param-name>
		<param-value>
			/WEB-INF/faces-config1.xml,
			/WEB-INF/faces-config2.xml,
			/WEB-INF/faces-config3.xml 
		</param-value>
</context-param>
```