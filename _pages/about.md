---
permalink: /
title: ""
# excerpt: "About me"
# title: "Academic Pages is a ready-to-fork GitHub Pages template for academic personal websites"
author_profile: true
redirect_from: 
  - /about/
  - /about.html 
---
<div id="About_Me">
<h1 style="margin-top: 0px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 10px;">👋 About Me</h1>
<!-- 第一段介绍 -->
<p style="margin: 8px 0 12px 0;">
I am a second-year research master’s student at Tsinghua University. My research interests span Computer Vision, AI agents, AIGC, Reinforcement Learning, Transfer Learning, Embodied AI, MLLM & LLM & VLA. 
<!-- I would like to realize AGI for the benefit of humanity through generative AI.  -->
<!-- My current research focuses on Computer Vision, Vision Generation, Reinforcement Learning, Transfer Learning, MLLM & LLM & VLA. Here is my Email:
hgb24@mails.tsinghua.edu.cn -->
</p>
<!-- <p style="margin: 4px 0 16px 0;">
My google scholar is here
<a href="你的GoogleScholar链接"><img src="https://www.google.com/search?q=https://img.shields.io/badge/citations-75-blue" alt="citations"></a>
</p> -->
<!-- 学历介绍 -->
<p style="margin: 0 0 12px 0;">
🎓 I graduated first in my college (rank 3/109) with a B.S. in Cyberspace security of computer science school from the <a href="https://www.uestc.edu.cn/">UESTC (University of Electronic Science and Technology of China) </a> in 2024. I am now a second-year master's student at Tsinghua University, expected to graduate in Fall 2027.
</p>
<!-- 红色高亮寻找职位部分 -->

<div style="color: #d9534f; font-weight: bold; margin: 20px 0;">
<p style="margin: 8px 0 12px 0;">
🔥 I am actively seeking PhD position starting Fall 2027 in MLLM, AIGC, and Embodied AI !
</p>
<p style="margin: 8px 0 12px 0;">
🔥 I am looking for RA/visiting student opportunities in MLLM, AIGC, and Embodied AI !
</p>
</div>
Feel free to reach out: hgb24@mails.tsinghua.edu.cn. 🙋‍♂️ If you are interested in working with me, feel free to drop me an email.
</div>

<!-- News 新闻板块 -->
<div id="News">
  <h1 style="margin-top: 10px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 10px;">
    🔥 News
  </h1>

  <ul class="news-list">
    <li>
      <strong>2025.12:</strong> 🎉 We have released a new paper
      <a class="link-blue" href="#" target="_blank">ReflexFlow</a>
      for alleviating exposure bias in Flow Matching.
    </li>

    <li>
      <strong>2025.09:</strong> 🎉 We have released a new paper
      <a class="link-blue" href="https://hf618.github.io/VERL.github.io/" target="_blank">VERL</a>
      on Reinforcement Learning for reasoning LLM.
    </li>

    <li>
      <strong>2025.09:</strong> 📄 Our
      <a class="link-blue" href="#" target="_blank">OTQMS</a>
      for computing the optimal transfer quantities in transfer learning
      is accepted by <span class="conf-red">NeurIPS</span> 2025.
    </li>

    <li>
      <strong>2024.09:</strong> 📄 Our
      <a class="link-blue" href="#" target="_blank">unleash-then-eliminate</a>
      method for alleviating the production of hallucinations while generating sentences with more details
      is accepted by <span class="conf-red">NeurIPS</span> 2024.
    </li>
  </ul>
</div>


<div id="publications">
  
  <h1 style="margin-top: 0px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 0px;">
    📝 Publications 
    <span style="font-size: 14px; font-weight: normal; color: #666; margin-left: 8px; vertical-align: middle;">
      (* Equal Contribution, † Corresponding Authors)
    </span>
  </h1>
  
  {% capture written_year %}'None'{% endcapture %}
  
  {% for post in site.publications reversed %}
    
    {% if forloop.last %}
      {% include archive-single.html is_last=true %}
    {% else %}
      {% include archive-single.html %}
    {% endif %}

  {% endfor %}
  
</div>

<div id="Honors_and_Awards"> <h1 style="margin-top: 0px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 15px;">🎖 Honors and Awards</h1>
  
  <ul style="list-style-type: disc; padding-left: 20px; font-size: 16px; line-height: 1.6;">
    
    <li style="margin-bottom: 8px;">
      <span style="font-weight: bold;">Merit-based Scholarships (University and National Level).</span> 
      (3次校一等奖学金, 2次国家奖学金)
    </li>
    
    <li style="margin-bottom: 8px;">
      <span style="font-weight: bold;">Outstanding Graduates (University and Provincial Level), 2024.05.</span> 
      (校、省级优秀毕业生)
    </li>
    
    <li style="margin-bottom: 8px;">
      <span style="font-weight: bold;">National Cybersecurity Contest Second Prize, 2023.08.</span> 
      (全国大学生信息安全竞赛国家二等奖)
    </li>

    <li style="margin-bottom: 8px;">
      <span style="font-weight: bold;">Mathematical Modeling Contests (The First Prize of Provincial Level on CUMCM, The Honorable Mention of American MCM/ICM).</span> 
      (全国数模省一等奖、美国数模 Honorable Mention)
    </li>

  </ul>

</div>

<!-- 3. Educations 模块 -->
<div id="Educations"> <h1 style="margin-top: 0px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 15px;">🏫 Educations</h1>
  
  <ul style="list-style-type: disc; padding-left: 20px; font-size: 16px; line-height: 1.6;">
    
    <li style="margin-bottom: 10px;">
      <span style="font-style: italic; font-weight: bold;">2024.08 - 2027.06</span>, M.Eng. in Data Science and Information Technology @ 
      <a href="https://www.sigs.tsinghua.edu.cn/" target="_blank" style="text-decoration: underline;">Shenzhen International Graduate School (SIGS), Tsinghua University</a>, Shenzhen.
    </li>

    <li style="margin-bottom: 10px;">
      <span style="font-style: italic; font-weight: bold;">2021.06 - 2024.06</span>, B.Eng. in Cyber Security @ 
      <a href="https://www.uestc.edu.cn/" target="_blank" style="text-decoration: underline;">School of Computer Science and Engineering (Cyber Security), UESTC</a>, Chengdu.
    </li>

    <li style="margin-bottom: 10px;">
      <span style="font-style: italic; font-weight: bold;">2020.09 - 2021.06</span>, Engineering Experiment Class (Electronic Engineering) @ 
      <a href="https://www.uestc.edu.cn/" target="_blank" style="text-decoration: underline;">School of Electronic Science and Engineering, UESTC</a>, Chengdu.
    </li>

  </ul>

</div>


<!-- 4. Experiences 模块 -->
<div id="Experiences"> <h1 style="margin-top: 0px; border-bottom: 1px solid #f2f3f3; padding-bottom: 5px; margin-bottom: 15px;">💻 Experiences</h1>
  
  <ul style="list-style-type: disc; padding-left: 20px; font-size: 16px; line-height: 1.6;">
    
    <li style="margin-bottom: 20px;">
      <span style="font-style: italic; font-weight: bold;">2025.06 - 2025.12</span>, Algorithm Researcher @ 
      <a href="https://www.huawei.com/" target="_blank" style="text-decoration: underline; color: #000;"><strong>Huawei 2012 Lab (Central Media Institute)</strong></a>, Shenzhen.
      
      <div style="font-size: 0.95rem; color: #444; margin-top: 6px; text-align: justify;">
        <strong>Task:</strong> Video Generation Foundation Model Training (Pangu-T2V, 4.5B).<br>
        <ul style="list-style-type: circle; padding-left: 20px; margin-top: 4px; margin-bottom: 0;">
          <li><strong>Data Enhancement:</strong> Utilized Qwen2.5 for video recaptioning; implemented pipelines to remove subtitles, watermarks, logos, and black borders to improve data quality.</li>
          <li><strong>Training Strategy:</strong> Conducted mixed training with image and video data; performed Time-Shifting training and inference tests.</li>
          <li><strong>Optimization:</strong> Monitored main experimental results; conducted inter-frame loss testing and reproduced RePa self-supervision methods.</li>
        </ul>
      </div>
    </li>

    <li style="margin-bottom: 20px;">
      <span style="font-style: italic; font-weight: bold;">2024.10 - 2025.03</span>, Algorithm Engineer @ 
      <strong>Shenzhen Zhimou Future Tech(智眸未来科技)</strong>, Shenzhen.
      
      <div style="font-size: 0.95rem; color: #444; margin-top: 6px; text-align: justify;">
        <strong>Task:</strong> Improving Accuracy & Efficiency of Action Detection.<br>
        <ul style="list-style-type: circle; padding-left: 20px; margin-top: 4px; margin-bottom: 0;">
          <li><strong>Algorithm Optimization:</strong> Reproduced SOTA papers utilizing multi-layer interaction between human and object information, achieving >95% action recognition accuracy.</li>
          <li><strong>Efficiency:</strong> Optimized the detection pipeline, reducing latency from 200ms/frame to 50ms/frame, enabling real-time detection.</li>
          <li><strong>Outcome:</strong> Patent <em>"A Method, Device, Equipment and Storage Medium for Action Detection"</em> (No. CN119649472A).</li>
        </ul>
      </div>
    </li>

  </ul>

</div>


<!-- This is the front page of a website that is powered by the [Academic Pages template](https://github.com/academicpages/academicpages.github.io) and hosted on GitHub pages. [GitHub pages](https://pages.github.com) is a free service in which websites are built and hosted from code and data stored in a GitHub repository, automatically updating when a new commit is made to the repository. This template was forked from the [Minimal Mistakes Jekyll Theme](https://mmistakes.github.io/minimal-mistakes/) created by Michael Rose, and then extended to support the kinds of content that academics have: publications, talks, teaching, a portfolio, blog posts, and a dynamically-generated CV. Incidentally, these same features make it a great template for anyone that needs to show off a professional template!

 You can fork [this template](https://github.com/academicpages/academicpages.github.io) right now, modify the configuration and Markdown files, add your own PDFs and other content, and have your own site for free, with no ads!

A data-driven personal website
======
Like many other Jekyll-based GitHub Pages templates, Academic Pages makes you separate the website's content from its form. The content & metadata of your website are in structured Markdown files, while various other files constitute the theme, specifying how to transform that content & metadata into HTML pages. You keep these various Markdown (.md), YAML (.yml), HTML, and CSS files in a public GitHub repository. Each time you commit and push an update to the repository, the [GitHub pages](https://pages.github.com/) service creates static HTML pages based on these files, which are hosted on GitHub's servers free of charge.

Many of the features of dynamic content management systems (like Wordpress) can be achieved in this fashion, using a fraction of the computational resources and with far less vulnerability to hacking and DDoSing. You can also modify the theme to your heart's content without touching the content of your site. If you get to a point where you've broken something in Jekyll/HTML/CSS beyond repair, your Markdown files describing your talks, publications, etc. are safe. You can rollback the changes or even delete the repository and start over - just be sure to save the Markdown files! You can also write scripts that process the structured data on the site, such as [this one](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb) that analyzes metadata in pages about talks to display [a map of every location you've given a talk](https://academicpages.github.io/talkmap.html).

For those users that need more advanced functionality, the template also supports the following popular tools:
- [MathJax](https://www.mathjax.org/) for mathematical equations
- [Mermaid](https://mermaid.js.org/) for diagraming
- [Plotly](https://plotly.com/javascript/) for plotting

Getting started
======
1. Register a GitHub account if you don't have one and confirm your e-mail (required!)
1. Fork [this template](https://github.com/academicpages/academicpages.github.io) by clicking the "Use this template" button in the top right. 
1. Go to the repository's settings (rightmost item in the tabs that start with "Code", should be below "Unwatch"). Rename the repository "[your GitHub username].github.io", which will also be your website's URL.
1. Set site-wide configuration and create content & metadata (see below -- also see [this set of diffs](https://archive.is/3TPas) showing what files were changed to set up [an example site](https://getorg-testacct.github.io) for a user with the username "getorg-testacct")
1. Upload any files (like PDFs, .zip files, etc.) to the files/ directory. They will appear at https://[your GitHub username].github.io/files/example.pdf.  
1. Check status by going to the repository settings, in the "GitHub pages" section

Site-wide configuration
------
The main configuration file for the site is in the base directory in [_config.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_config.yml), which defines the content in the sidebars and other site-wide features. You will need to replace the default variables with ones about yourself and your site's github repository. The configuration file for the top menu is in [_data/navigation.yml](https://github.com/academicpages/academicpages.github.io/blob/master/_data/navigation.yml). For example, if you don't have a portfolio or blog posts, you can remove those items from that navigation.yml file to remove them from the header. 

Create content & metadata
------
For site content, there is one Markdown file for each type of content, which are stored in directories like _publications, _talks, _posts, _teaching, or _pages. For example, each talk is a Markdown file in the [_talks directory](https://github.com/academicpages/academicpages.github.io/tree/master/_talks). At the top of each Markdown file is structured data in YAML about the talk, which the theme will parse to do lots of cool stuff. The same structured data about a talk is used to generate the list of talks on the [Talks page](https://academicpages.github.io/talks), each [individual page](https://academicpages.github.io/talks/2012-03-01-talk-1) for specific talks, the talks section for the [CV page](https://academicpages.github.io/cv), and the [map of places you've given a talk](https://academicpages.github.io/talkmap.html) (if you run this [python file](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.py) or [Jupyter notebook](https://github.com/academicpages/academicpages.github.io/blob/master/talkmap.ipynb), which creates the HTML for the map based on the contents of the _talks directory).

**Markdown generator**

The repository includes [a set of Jupyter notebooks](https://github.com/academicpages/academicpages.github.io/tree/master/markdown_generator
) that converts a CSV containing structured data about talks or presentations into individual Markdown files that will be properly formatted for the Academic Pages template. The sample CSVs in that directory are the ones I used to create my own personal website at stuartgeiger.com. My usual workflow is that I keep a spreadsheet of my publications and talks, then run the code in these notebooks to generate the Markdown files, then commit and push them to the GitHub repository.

How to edit your site's GitHub repository
------
Many people use a git client to create files on their local computer and then push them to GitHub's servers. If you are not familiar with git, you can directly edit these configuration and Markdown files directly in the github.com interface. Navigate to a file (like [this one](https://github.com/academicpages/academicpages.github.io/blob/master/_talks/2012-03-01-talk-1.md) and click the pencil icon in the top right of the content preview (to the right of the "Raw | Blame | History" buttons). You can delete a file by clicking the trashcan icon to the right of the pencil icon. You can also create new files or upload files by navigating to a directory and clicking the "Create new file" or "Upload files" buttons. 

Example: editing a Markdown file for a talk
![Editing a Markdown file for a talk](/images/editing-talk.png)

For more info
------
More info about configuring Academic Pages can be found in [the guide](https://academicpages.github.io/markdown/), the [growing wiki](https://github.com/academicpages/academicpages.github.io/wiki), and you can always [ask a question on GitHub](https://github.com/academicpages/academicpages.github.io/discussions). The [guides for the Minimal Mistakes theme](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) (which this theme was forked from) might also be helpful. -->
