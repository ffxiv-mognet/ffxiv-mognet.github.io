---
layout: with-nav
---



  <div class="level">
    <div class="level-left">
      <p class="level-item">
      </p>
    </div>
    <div class="level-right">
      <p class="level-item">
        <span id="quest-count-remain"></span> / <span id="quest-count-total">{{ page.quests|size}}</span>
      </p>
    </div>
  </div>

  <table class="table is-fullwidth">
      <thead>
          <tr>
              {% if page.nonsequential %}
                <th></th>
              {% else %}
                <th style="width: 5em">No.</th>
              {% endif %}
              <th>Quest</th>
              <th id="quest-table-header-level">Level</th>
              <th style="width: 20em">Location</th>
              <th>Unlocks</th>
              <th>Requires</th>
          </tr>
      </thead>
      <tbody>
        {% for quest in page.quests %}
        <tr class="quest-row" data-rowid="{{quest.rowId}}" data-nonsequential="{{quest.nonsequential}}">
          <td>
            <label class="checkbox">
              <input 
                type="checkbox" 
                class="checkbox questCheckbox" 
                id="completed-{{quest.rowId}}"
                onchange="handleQuestChecked({{quest.rowId}})"
                />
              {% if quest.partQuestNo %}
              #{{quest.partQuestNo}}
              {% endif %}
            </label>
          </td>
          <!-- quest -->
          <td class="quest-col">
            <div class="level clickable" onclick="toggleDetail({{quest.rowId}})">
              <div class="level-left">
                <p class="level-item">
                  <span class="icon-text">
                    <span class="icon"><i class="quest-{{quest.icon}}"></i></span>
                    <span class="quest-name">{{quest.name}}</span>
                  </span>
                </p>
              </div>
              <div class="level-right">
                <p class="level-item">
                  <span class="icon"><i id="row-chevron-{{quest.rowId}}" class="row-chevron fas fa-chevron-down"></i></span>
                </p>
              </div>
            </div>
            <div id="quest-detail-{{quest.rowId}}" class="quest-detail is-hidden">
              {% for step in quest.steps %}
                <ul class="quest-steps">
                    <li>
                        <label class="checkbox">
                          <input type="checkbox" class="checkbox" id="completed-step-{{quest.rowId}}-{{forloop.index}}"/>
                          <span class="name">{{ step.name }}</span>
                          <span class="tag is-light">
                              {{ step.location}} {{ step.coords }}
                          </span>
                        </label>
                    </li>
                </ul>
              {% endfor %}
              {% if quest.description %}
              <blockquote>
                {{quest.description}}
              </blockquote>
              {% endif %}
            </div>
          </td>
          <!-- level -->
          <td class="clickable" 
              onclick="toggleDetail({{quest.rowId}})" 
              data-xp="{{quest.rewards.xp.avg}}" 
              title="{{quest.rewards.xp.avg}} XP"
              id="level-{{quest.rowId}}"
              >
              Lv.{{quest.level}}
          </td>
          <!-- issuer -->
          <td class="clickable" onclick="toggleDetail({{quest.rowId}})">
            <div class="npc">
              {{ quest.issuer.name }}
              <span class="tag is-light">
                  {{ quest.issuer.location}} {{ quest.issuer.coords }}
              </span>
            </div>
          </td>
          <td><!-- unlocks -->
              {% if quest.soloDuty %}
              <div>
                  <span class="icon-text">
                      <span class="icon"><i class="solo-duty"></i></span>
                      <span>Solo Duty Lv.{{ quest.soloDuty.levelSync }}</span>
                  </span>
              </div>
              {% endif %}
              {% for unlock in quest.unlocks %}
                {% if unlock.link %}<a href="{{unlock.link}}">{% endif %}
                <div title="{%if unlock.location%}{{unlock.location}} {{unlock.coords}}{%endif%}">
                    <span class="icon-text">
                        <span class="icon"><i class="{{unlock.type}}"></i></span>
                        <span>{{unlock.name}}</span>
                    </span>
                </div>
                {% if unlock.link %}</a>{% endif %}
              {% endfor %}
              {% for unlock in site.data.questunlocks.unlocks[quest.rowId] %}
                <div>
                  {% if unlock.link %}<a href="{{unlock.link}}">{% endif %}
                    <span class="icon-text">
                        <span class="icon"><i class="{{unlock.type}}"></i></span>
                        <span>{{unlock.name}}</span>
                    </span>
                  {% if unlock.link %}</a>{% endif %}
                </div>
              {% endfor %}
              {% for reward in quest.rewards.items %}
              <div class="reward-item" title="{{reward.item.category.name}}">
                <a href="https://garlandtools.org/db/#item/{{reward.item.id}}" target="garlandtools">
                <span class="icon-text">
                    <span class="icon"><i class="item-category-{{reward.item.category.icon}}"></i></span>
                    <span>{{ reward.item.name }}</span>
                </span>
                </a>
              </div>
              {% endfor %}
              {% for reward in quest.rewards.optional %}
              <span class="optional-reward-item" title="{{reward.item.name}} - {{reward.item.category.name}}">
                <a href="https://garlandtools.org/db/#item/{{reward.item.id}}" target="garlandtools">
                <span class="icon-text">
                    <span class="icon"><i class="item-category-{{reward.item.category.icon}}"></i></span>
                </span>
                </a>
              </span>
              {% endfor %}
          </td>
          <td><!-- requires -->
              {% for required in quest.requires %}
                  {% if required.link %}<a href="{{required.link}}">{% endif %}
                  <div class="quest-req" data-rowid="{{required.rowId}}" title="{{required.genre}}">
                      <span class="icon-text">
                          <span class="icon"><i class="quest-{{required.icon}}"></i></span>
                          <span>{{required.name}}</span>
                      </span>
                  </div>
                  {% if required.link %}</a>{% endif %}
              {% endfor %}
          </td>
        </tr>
        {% endfor %}
      </tbody>
  </table>

{{content}}

<script>

document.addEventListener("DOMContentLoaded", async () => {
  var checkShowFinished = document.getElementById("check-showFinished");
  const showFinished = getLocalFlag("quest:config", "showFinished")
  setShowFinished(showFinished)
  checkShowFinished.checked = showFinished
  checkShowFinished.onchange = (evt) => { setShowFinished(evt.target.checked) }

  updateRows();
})

function updateRemainCount() {
  var questCountRemain = document.getElementById("quest-count-remain")

  var checks = document.getElementsByClassName("questCheckbox")
  var finishedCount = 0;
  for (const it of checks) {
    if (it.checked) finishedCount += 1
  }
  questCountRemain.innerHTML = checks.length - finishedCount
}

function setShowFinished(value) {
  window.questsShowFinished = value
  setLocalFlag("quest:config", "showFinished", value)

  if (window.questsShowFinished) {
    removeHiddenFinishedStyle('quest-row')
  } else {
    appendHiddenFinishedStyle('quest-row')
  }
}

function updateRows() {
  const rows = document.getElementsByClassName("quest-row");
  const tbody = rows[0].parentNode

  var xp = 0
  for (const row of rows) {
    const checkbox = document.getElementById(`completed-${row.dataset.rowid}`)
    const isFinished = isQuestFinished(row.dataset.rowid)

    const levelTd = document.getElementById(`level-${row.dataset.rowid}`)
    const quest_xp = Number(levelTd.dataset.xp)
    levelTd.setAttribute('title', `${quest_xp.toLocaleString()} XP`)

    if (isFinished) {
        row.classList.add("is-finished")
        checkbox.checked = true
    } else {
        row.classList.remove("is-finished")
        checkbox.checked = false
        if (quest_xp) {
          xp += quest_xp
        }
    }
  }
  const levelHeader = document.getElementById("quest-table-header-level");
  levelHeader.setAttribute('title', `${xp.toLocaleString()} XP`)

  const requireds = document.getElementsByClassName("quest-req");
  for (const row of requireds) {
    const isFinished = isQuestFinished(row.dataset.rowid)
    if (isFinished) {
        row.classList.add("is-finished")
    } else {
        row.classList.remove("is-finished")
    }
  }


  updateRemainCount();
}

function toggleDetail(rowId) {
  const chevron = document.getElementById(`row-chevron-${rowId}`)
  const detail = document.getElementById(`quest-detail-${rowId}`)
  const currentIsOpen = chevron.classList.contains("fa-chevron-up")

  // collapse all others
  const details = document.getElementsByClassName('quest-detail')
  for (const it of details) {
    it.classList.add("is-hidden")
  }
  const chevrons = document.getElementsByClassName('row-chevron')
  for (const it of chevrons) {
    it.classList.remove("fa-chevron-up")
    it.classList.add("fa-chevron-down")
  }

  // expand this one
  if (!currentIsOpen) {
    detail.classList.remove("is-hidden")
    chevron.classList.add("fa-chevron-up")
  }
}

function getAllNextSiblings(node) {
  return getAllSiblings(node, 'nextSibling')
}
function getAllPreviousSiblings(node) {
  return getAllSiblings(node, 'previousSibling')
}
function getAllSiblings(node, propertyName) {
  propertyName = propertyName || 'previousSibling'
  const siblings = []
  while (node[propertyName]) {
    if (node[propertyName].nodeType != Node.TEXT_NODE) {
      siblings.push(node[propertyName])
    }
    node = node[propertyName]
  }
  return siblings
}

function handleQuestChecked(rowId) {
  const row = document.querySelector(`[data-rowid="${rowId}"]`)
  const checkbox = document.getElementById(`completed-${rowId}`)

  {% if page.nonsequential %}
  const extra = []
  {% else %}
  const extra = checkbox.checked 
    ? getAllPreviousSiblings(row) 
    : getAllNextSiblings(row)
  {% endif %}
  
  setQuestFinished(row.dataset.rowid, checkbox.checked)
  if (row.dataset.nonsequential != "true") {
    for (var node of extra) {
      if (node.dataset.nonsequential == "true") continue;
      setQuestFinished(node.dataset.rowid, checkbox.checked)
    }
  }

  updateRows();
}
</script>