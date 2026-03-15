Welcome to the AIPM wiki! Below is my notes on AI Hypercomputer Infrastructure.

Source: AI Infrastructure: Introduction to AI Hypercomputer, Coursera. This course has helped me a lot, I highly recommend it.
Note: this is a course by Google, so there is a lot of ads embedded for Google Cloud. However, I've abstracted those to the best I can so we can get a bare bone version of AI hypercomputer infra. Enjoy!

1. AI Hypercomputer Architecture\
AI Hypercomputer is a supercomputing system that is optimized to support your artificial intelligence (AI) and machine learning (ML) workloads. It's an integrated system of performance-optimized hardware, open software, ML frameworks, and flexible consumption models.

Bottom layer: Performance-optimized hardware (compute, storage, networking)\
Mid layer: open software (ML framework, libraries, compute engine) \
Top layer: Consumption models (workload scheduler, CUD, Spot)\
<img width="339" height="284" alt="image" src="https://github.com/user-attachments/assets/306f3e62-ab50-404e-8f94-330a5fe73fe1" />


> Layer 1: Performance-optimized hardware
>> Compute
>>> Graphic Processing Units (GPUs): GPUs use thousands of cores for parallel processing, ideal for graphics and AI training\
>>> Central Processing Units (CPUs): CPUs are versatile, low-latency processors for general tasks\
>>> Tensor Processing Units (TPUs): Custom ASIC designed by Google specifically for TensorFlow machine learning workloads.

>> Storage
>>> AI Hypercomputer supports diverse options, including block, file, and object storage.
>>>> Block: raw, fast-access chunks (e.g., SAN, HDDs) for high-performance applications like databases.\
>>>> File: organizes data hierarchically into folders (e.g., NAS) for shared, intuitive file management. \
>>>> Object: manages data as flat, flexible units with rich metadata (e.g., cloud storage), offering massive, cost-effective scalability for unstructured data
>>> Caching is important to improve throughput (tokens per second, or requests per second) and latency (response time) 

>> Networking
>>> Google Cloud employs advanced network technologies, such as the Jupiter network fabric and optical circuit switching (OCS), to create highly scalable data center networks

> Layer 2: Open Software
>>  This layer features optimized versions of popular frameworks, libraries, compilers, reference projects, orchestration tools and operating systems, all working together seamlessly. The core goal is to simplify access to the powerful underlying TPUs and GPUs, significantly enhancing performance, boosting productivity, and improving the overall usability for AI tasks.
>>> Orchestration: To deploy and manage a large number of accelerators as a single unit\
<img width="1059" height="401" alt="image" src="https://github.com/user-attachments/assets/e899e413-a7ab-4d32-bb0a-6e9c22e4c4a1" />

>>> ML frameworks: for model development, the stack provides optimized support for key open-source machine learning frameworks (e.g., for Google, Jax, PyTorch, and Keras), leveraging the powerful compiler for peak performance on the hardware.

> Layer 3: Flexible consumption
>> In Google Cloud example, it provides a versatile range of consumption models for its AI Hypercomputer system, designed to optimize cost, flexibility, and resource availability for diverse AI/ML workloads.\
>>> On-demand pricing: maximum flexibility for bursting or unpredictable needs on a pay-as-you-go basis without preemption (diruption).\
>>> Batch processing or experimentation: lowest cost by utilizing spare capacity, though they are subject to preemption.\
>>> Committed use discounts (CUDs): for predictable, steady-state workloads; could provide big savings (30-55%).\
>>> Guaranteed consumption: guaranteed resource availability, reservations can be made for specific machine types and zones.

2.  The primary workloads where AI Hypercomputer can help are:
> Training AI at large scale
> Serving AI models at large scale
> Building AI applications with open frameworks

3. Deployment options
<img width="679" height="192" alt="image" src="https://github.com/user-attachments/assets/6b95eb43-34ab-4a53-bac7-19235a80e78c" />
> Direct Model (e.g., Google Compute Engine, GCE): most hands on and manual end of the spectrum. This self-managed route directly interacts with the fundamental compute resources, like Cloud TPU or Cloud GPU virtual machines.
>> When: absolute, granular control is paramount for highly specific or experimental needs.
>> Time to production: long
>> Control: highest, self-managed
>> Expertise: highest infrastructure engineering required

> Foundational approach with Google Kubernetes Engine (GKE): utilizes Google Kubernetes Engine (GKE) as a unified, cloud-native platform optimized for AI/ML training and serving.
>> When: organizations with Kubernetes expertise needing a balance of control and automation for large-scale distributed training or complex inference pipelines.
>> Time to Prod: long
>> Control: high, but GKE automates many underlying infrastructure tasks.
>> Expertise: deep Kubernetes and GKE knowledge

> Open frameworks integrated via Toolkits: like SDKs in API integration, this method provides Cluster Toolkit, a modular, Terraform-based toolkit designed to deploy repeatable, turnkey HPC, and AI/ML environments following Google Cloud best practices. 
>> Time to Prod: medium
>> Control: considerable control and leverages open-source tooling but reduces some of the manual configuration burden
>> Expertise: middle-ground for teams wanting best-practice architectures without designing every piece themselves

> Fully managed approach using Vertex AI and Cloud Run: most automated and light-touched way
>> When to choose: excellent for teams prioritizing speed, ease of use, and leveraging a fully integrated MLOps platform.
>> Time: shortest
>> Control: less granular control, less customization
>> Expertise: lowers the barrier to entry, accelerates time-to-value, and reduces the need for deep infrastructure expertise.
