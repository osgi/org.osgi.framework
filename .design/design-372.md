# Design: Java SPI Support in the OSGi Framework

- **Issue**: [osgi/osgi#372](https://github.com/osgi/osgi/issues/372)
- **Requirements**: [requirements-372.md](requirements-372.md)
- **Related**: Service Loader Mediator Specification (Chapter 133)
- **Status**: Draft

## Requirements

This design addresses all requirements R1 - R13 of [requirements-372.md](requirements-372.md).
Terminology (Service Loader, Service Type, Service Provider, Provider Configuration File, Consumer Bundle, Provider Bundle) is taken from that document.

| Requirement                         | Addressed in                                            |
|-------------------------------------|---------------------------------------------------------|
| R1 Transparent resource discovery   | Resource Lookup                                         |
| R2 Cross-bundle class loading       | Class Loading                                           |
| R3 Module boundary enforcement      | Provider Selection                                      |
| R4 No additional metadata           | Overview, Provider Selection                            |
| R5 Compatibility with Mediator      | Coexistence with the Service Loader Mediator            |
| R6 Dynamic behavior                 | Dynamic Behavior                                        |
| R7 Fragment support                 | Resource Lookup                                         |
| R8 Performance                      | Performance                                             |
| R9 Security                         | Security                                                |
| R10 Specification placement         | Specification Placement                                 |
| R11 Explicit class loader behavior  | Explicit Class Loaders                                  |
| R12 Technique neutrality            | Implementation Techniques                               |
| R13 Configurability                 | Framework Properties                                    |

## Technical Solution

### Overview

`java.util.ServiceLoader` interacts with the framework at exactly two points:

1. It calls `ClassLoader.getResources("META-INF/services/<ServiceType>")` to read Provider Configuration Files.
2. It loads each declared provider class by name with the same class loader (`Class.forName(name, false, loader)` / `loader.loadClass(name)`).

The design therefore changes the observable behavior of the **bundle class loader** (`BundleWiring.getClassLoader()`) for these two operations only.
No new service, no new manifest header, and no new capability namespace is introduced.
The behavior is defined in terms of the wiring model so that it is independent of the way the wire was created (R3, R12).

```
 Consumer bundle C                       Provider bundle P1 / P2
 imports com.example.api  ───wire───►    exports/imports com.example.api
 ServiceLoader.load(Api.class)           META-INF/services/com.example.api.Api
        │                                         ▲
        │ 1. getResources("META-INF/services/…")  │ local entries of P1, P2
        └──────────── aggregated ─────────────────┘
        │ 2. loadClass("p1.ApiImpl")
        └────────── delegated to P1 (declaring bundle) 
```

### Definitions

- **Service Type Package**: the package of the Service Type named in the resource path, e.g. `com.example.api` for `META-INF/services/com.example.api.Api`.
- **Service Type Capability**: the `osgi.wiring.package` capability for the Service Type Package that the Consumer Bundle is wired to, i.e. the capability provided by the target of the consumer's `BundleWire` in namespace `osgi.wiring.package` (or the package exported by a required bundle).
- **Participating Provider**: a bundle revision that is wired to the *same* Service Type Capability as the Consumer Bundle, or that provides that capability itself.

### Provider Selection (R3, R4, UC5)

For a resource lookup issued through the class loader of a consumer `BundleWiring` the framework computes the set of Participating Providers as follows:

1. Derive the Service Type Package from the resource name.
   If the name has no package (default package) or the consumer is not wired to that package, no aggregation happens and the lookup behaves as before.
2. Find the `BundleWire` of the consumer wiring that supplies the Service Type Package.
   The wire may stem from `Import-Package`, `Require-Bundle`, `DynamicImport-Package` or any other mechanism; only the existing wire matters.
   A `Require-Bundle` wire is considered for the Service Type Package if the required bundle exports it.
3. The Participating Providers are the provider of that wire (the exporter) and every other bundle wiring that holds a wire to the same capability (`BundleWiring.getRequiredWires` / `BundleCapability.getWiring().getProvidedWires`).
4. Bundles without such a wire never contribute, which also yields the version isolation demanded by UC5: providers wired to another version of the package are different capabilities and are not selected.

The consumer must not need `Import-Package` for the provider class package (R2) and the provider need not export it.
Provider bundles need no `osgi.serviceloader` capability (R4).

### Resource Lookup (R1, R7)

`ClassLoader.getResources(name)` for a name matching `META-INF/services/<fully qualified Service Type name>` returns, in this order:

1. the resources found by the existing delegation rules of the consumer's class loader (own content, fragments, imports, ...), and
2. for each Participating Provider (ordered by the framework's service ranking analog: bundle id ascending), the entries of the provider's *own* revision content, including attached fragments (R7), as `Bundle.getEntries`/`BundleWiring.findEntries` would return it without import delegation.

Duplicates (same URL) are removed.
`ClassLoader.getResource(name)` returns the first element of this enumeration.
`Bundle.getEntry` and `Bundle.findEntries` are unchanged.

Only the exact path `META-INF/services/<name>` is affected; every other resource lookup is untouched (R8).
The framework does not need to know whether the caller is `ServiceLoader` (R1, R12).

The returned URLs identify the originating bundle revision; this is how the second step (class loading) learns which provider declared a class.

### Class Loading (R2)

After resource lookup, `ServiceLoader` asks the consumer's class loader for the classes named in the files.
When `loadClass(name)` fails with the normal delegation rules, the framework consults the *declared provider set* of the consumer wiring:
the Participating Providers whose Provider Configuration File for any Service Type contains `name`.
The first such provider's class loader (`BundleWiring.getClassLoader()`) is asked to load the class **from its own revision** (local content and fragments, no further delegation to imports required by the consumer).
Because a provider class is only loadable when it was declared in a file that was returned to this consumer, a provider cannot expose arbitrary classes.

Consistency (UC5, R2): since selection is bound to the Service Type Capability, a provider's class is always linked against the same Service Type package version the consumer uses.
`ServiceLoader` additionally verifies `Service.class.isAssignableFrom(provider)` and reports a `ServiceConfigurationError` otherwise; with this design this should only happen when the provider bundle itself is wired inconsistently.

If the provider revision is no longer resolved or is uninstalled, loading throws `ClassNotFoundException` which `ServiceLoader` turns into its own `ServiceConfigurationError` (UC6).

### Dynamic Behavior (R6)

The Participating Provider set is computed from the wiring at lookup time and invalidated when the wiring changes (`FrameworkEvent.PACKAGES_REFRESHED`, resolve/unresolve of bundles).
A fresh `ServiceLoader.load()` therefore sees the current providers.
Already created `ServiceLoader` instances keep their own cache; the framework only makes sure that instantiating a provider of a stale bundle fails (see Class Loading).
A stopped (but resolved) bundle remains eligible because the wire still exists; the standard rules for loading classes from non-active bundles (lazy activation) apply.

### Explicit Class Loaders (R11)

The aggregation is a property of the *bundle class loader* of the consumer only.
`ServiceLoader.load(Class, ClassLoader)` with any other loader (e.g. the system or platform loader, a user-defined `URLClassLoader`) never reaches the framework code and therefore sees the same providers as in a plain Java application.
Implementations that use other techniques (e.g. weaving) must make sure that such calls are not redirected (see Implementation Techniques).
`ServiceLoader.load(Class)` (thread context class loader) is aggregated if and only if the TCCL is a bundle class loader of a participating wiring.

### Coexistence with the Service Loader Mediator (R5)

Framework-level SPI support is independent of the Service Loader Mediator.
It never evaluates `osgi.serviceloader` or `osgi.serviceloader.processor` capabilities and requirements and has no dependency on a mediator bundle being present.
It only reacts to wires and `META-INF/services/` resources.

The two mechanisms overlap only when the same provider could be reached by both, i.e. a provider that has both an `osgi.serviceloader` capability and a configuration file, used by a consumer that requires `osgi.serviceloader.processor` and is also wired to the Service Type Package.
The Mediator replaces the `ServiceLoader` calls of such consumers, so what the consumer observes is defined by the Mediator specification and the framework lookup is not involved.
Providers without Mediator metadata remain visible through framework-level SPI support only.
The Mediator specification is not changed by this design and remains valid.

Open question: is this "do not interfere" definition sufficient for R5, or must the framework explicitly de-duplicate providers (which would require it to know about the Mediator's capabilities)?

### Framework Properties (R13)

One new framework launching property is defined as a constant in `org.osgi.framework.Constants`:

| Property                           | Values                | Default   | Meaning                                                                          |
|------------------------------------|-----------------------|-----------|----------------------------------------------------------------------------------|
| `org.osgi.framework.serviceloader` | `enabled`, `disabled` | `enabled` | `disabled` preserves the strict explicit-wiring-only behavior; no aggregation at all |

Unknown values fall back to the default.
R13 also asks for configuring the relation to the Mediator.
Since the design keeps both mechanisms independent, no such property is proposed.
Open question: is a property to exclude providers with `osgi.serviceloader` capabilities from framework-level discovery needed after all?

### Security (R9)

When a security manager is present, a provider's resources and classes are only made visible to the consumer if the permissions that already allowed the wire are held:
`PackagePermission[<service type package>, IMPORT]` for the consumer and `PackagePermission[<service type package>, EXPORT]` for the provider.
The exact permission model is an open question.
Resources/classes of providers whose permission check fails are silently omitted instead of throwing, so that a single denied provider does not break lookup.

### Performance (R8)

- The name filter (`META-INF/services/` prefix) is a cheap string check done before any other work.
- The Participating Provider set per (consumer wiring, Service Type Capability) is computed lazily and cached; it is dropped when the wiring is refreshed.
- Class loading for names not declared by any provider does not consult the provider set at all.

### Implementation Techniques (R12)

The specification describes only the observable behavior of the consumer's bundle class loader.
Examples that satisfy it, without being mandated:

- extending the bundle class loader's `getResources`/`loadClass` fallback,
- call-stack inspection (`StackWalker`) to detect `ServiceLoader` callers, which would also satisfy R11 for foreign loaders,
- bytecode weaving of `ServiceLoader` call sites.

Because R1 allows any resource lookup to return the aggregated result, class-loader-level implementations need no caller detection.

### Specification Placement (R10)

The feature is specified in the Core Framework specification as a new section of the *Module Layer* chapter (3), plus new constants in `org.osgi.framework.Constants` and a short note in the Service Loader Mediator chapter (133) describing the relationship.
The Mediator remains valid and is not deprecated.

## Data Transfer Objects

An introspection DTO is proposed as a concrete discussion basis.
It may be dropped if it turns out not to be useful.

The participating providers can be derived from `BundleWiringDTO`, but the result depends on the Provider Configuration Files which are not part of the wiring DTOs.
A dedicated DTO answers "which providers would a `ServiceLoader` in this bundle see for this Service Type, and why?" without re-implementing the selection rules.

`ServiceLoaderDTO` (package `org.osgi.framework.dto`) describes one Service Type as seen from one consumer wiring:

| Field          | Type                       | Description                                                                            |
|----------------|----------------------------|----------------------------------------------------------------------------------------|
| `consumer`     | `long`                     | Bundle id of the consumer bundle                                                       |
| `serviceType`  | `String`                   | Fully qualified name of the Service Type                                               |
| `capability`   | `CapabilityRefDTO`         | The `osgi.wiring.package` capability the consumer is wired to for the Service Type Package |
| `providers`    | `List<ServiceProviderDTO>` | The providers in lookup order                                                          |

`ServiceProviderDTO` (own top-level class in `org.osgi.framework.dto`):

| Field         | Type     | Description                                                                              |
|---------------|----------|------------------------------------------------------------------------------------------|
| `bundle`      | `long`   | Bundle id of the Provider Bundle                                                         |
| `revision`    | `int`    | Id of the bundle revision (matches `BundleRevisionDTO.id`)                               |
| `className`   | `String` | Fully qualified name of the Service Provider class                                       |
| `resource`    | `String` | URL of the Provider Configuration File that declared the class                           |

Both are snapshots, `@NotThreadSafe`, extend `org.osgi.dto.DTO`, and only have public fields.
`CapabilityRefDTO` already exists in `org.osgi.resource.dto` (also used by `BundleWiringDTO` wires) and is reused instead of duplicating wiring information.

Access follows the existing adapt pattern, directly on the `Bundle` (like `BundleDTO` and `ServiceReferenceDTO[]`):

```java
ServiceLoaderDTO[] dtos = bundle.adapt(ServiceLoaderDTO[].class);
```

`BundleWiring.adapt(ServiceLoaderDTO[].class)` returns the same result for a specific wiring, e.g. a non-current one.
`Bundle.adapt` returns `null` if the bundle has no current wiring.

The result contains one entry per Service Type for which the wiring currently resolves at least one provider.
Reading it requires the same permission as adapting `BundleWiringDTO` (`AdminPermission[bundle, RESOURCE]`) because it reveals provider content.
When the feature is disabled the result is an empty array.

Open questions:

1. Are `Bundle.adapt` and `BundleWiring.adapt` the right entry points, or should there also be one on `FrameworkWiring` for the whole framework?
2. Does computing `className` require reading all configuration files eagerly, and is that acceptable for a diagnostic call?
3. Should the DTO also list *rejected* providers (e.g. denied by permission, not wired) with a reason, which is where it would be most useful for debugging?

## API Sketch

`org.osgi.framework.Constants` (package version `1.11.0` → `1.12.0`):

```java
/**
 * Framework launching property specifying whether the framework provides
 * support for {@code java.util.ServiceLoader}. Values are
 * {@link #FRAMEWORK_SERVICELOADER_ENABLED} (default) and
 * {@link #FRAMEWORK_SERVICELOADER_DISABLED}.
 * @since 1.12
 */
String	FRAMEWORK_SERVICELOADER					= "org.osgi.framework.serviceloader";

String	FRAMEWORK_SERVICELOADER_ENABLED			= "enabled";

String	FRAMEWORK_SERVICELOADER_DISABLED		= "disabled";
```

`org.osgi.framework.dto` (package version `1.8` → `1.9`):

```java
@NotThreadSafe
public class ServiceLoaderDTO extends DTO {
	/** Bundle id of the consumer bundle. */
	public long						consumer;

	/** Fully qualified name of the Service Type. */
	public String					serviceType;

	/** The package capability the consumer is wired to for the Service Type Package. */
	public CapabilityRefDTO			capability;

	/** The providers in lookup order. */
	public List<ServiceProviderDTO>	providers;
}

@NotThreadSafe
public class ServiceProviderDTO extends DTO {
	public long		bundle;
	public int		revision;
	public String	className;
	public String	resource;
}
```

The only other new API is the additional adapt target `ServiceLoaderDTO[]` documented on `Bundle.adapt(Class)` and `BundleWiring.adapt(Class)`.
No new service interfaces are required; behavior is specified on the existing `BundleWiring.getClassLoader()` contract (Javadoc of `BundleReference`/`BundleWiring#getClassLoader` is extended to refer to the new section).

## Open Questions

1. Final name and values of the framework property (see Framework Properties).
2. Exact permission model (see Security).
3. Ordering of aggregated resources: by bundle id, or consumer-first then providers by bundle id as proposed?
4. Should a provider class be loadable only if the resource that declared it was actually returned from a lookup on the same class loader, or is a wiring-based check enough?
5. Handling of `ServiceLoader` module-path (JPMS `provides`) providers: out of scope here, to be confirmed.
6. Behavior of lookups with `DynamicImport-Package` when the wire does not yet exist at the time of the lookup (proposal: no wire, no aggregation).
