<template>
  <div class="studio-booking">
    <!-- 移动端顶部导航 -->
    <div class="mobile-nav" v-if="isMobile">
      <div class="mobile-nav-header">
        <h1>未完创作影棚预约</h1>
              <div class="mobile-copyright-badge">
        Designed by Mutsumi
      </div>
        <el-icon class="menu-icon" @click="showMobileMenu = !showMobileMenu">
          <Menu />
        </el-icon>
      </div>

      <div class="mobile-menu" v-if="showMobileMenu">
        <el-button
          type="primary"
          @click="
            showAddDialog = true;
            showMobileMenu = false;
          "
          class="mobile-menu-item"
        >
          <el-icon><Plus /></el-icon> 新增预约
        </el-button>
        <el-button
          type="success"
          @click="
            showSceneDialog = true;
            showMobileMenu = false;
          "
          class="mobile-menu-item"
        >
          <el-icon><Setting /></el-icon> 管理棚景
        </el-button>
      </div>
    </div>

    <!-- PC端头部 -->
    <el-header class="header" v-if="!isMobile">
      <h1>未完创作影棚预约</h1>
          <div class="copyright-badge">
      Designed by Mutsumi
    </div>
      <div class="header-controls">
        <el-button type="primary" @click="showAddDialog = true">
          <el-icon><Plus /></el-icon> 新增预约
        </el-button>
        <el-button type="success" @click="showSceneDialog = true">
          <el-icon><Setting /></el-icon> 管理棚景
        </el-button>
      </div>
    </el-header>

    <!-- 维度切换器 -->
    <div class="dimension-switcher">
      <el-tabs v-model="activeDimension" @tab-change="handleDimensionChange">
        <el-tab-pane label="总览" name="overview"></el-tab-pane>
        <el-tab-pane label="日历" name="calendar"></el-tab-pane>
        <el-tab-pane label="时间线" name="timeline"></el-tab-pane>
        <el-tab-pane label="表格" name="table"></el-tab-pane>
          <el-tab-pane label="统计" name="stats"></el-tab-pane> <!-- 新添加：统计页签 -->

      </el-tabs>
    </div>

    <!-- 总览界面 -->
    <div v-if="activeDimension === 'overview'" class="dimension-container">
      <div class="dimension-header">
        <h2>今日预约总览</h2>
        <div class="dimension-controls">
          <el-date-picker
            v-model="overviewDate"
            type="date"
            placeholder="选择日期"
            size="small"
            @change="fetchOverview"
          />
        </div>
      </div>

      <div class="overview-cards">
        <el-card
          v-for="scene in scenes"
          :key="scene.id"
          class="overview-card"
          :style="{ borderTop: `4px solid ${getSceneColor(scene.name)}` }"
          @click="jumpToTimelineForDate(overviewDate, scene.name)"
        >
          <div class="overview-card-content">
            <div class="scene-title">
              <h3>{{ scene.name }}</h3>
              <el-tag :type="getTagType(scene.name)" size="small">
                {{ getSceneBookingCount(scene.id) }}个
              </el-tag>
            </div>

            <div
              v-if="getSceneBookings(scene.id).length > 0"
              class="booking-list"
            >
              <div
                v-for="booking in getSceneBookings(scene.id)"
                :key="booking.id"
                class="booking-item"
              >
                <div class="booking-time">
                  {{ booking.start_time }} - {{ booking.end_time }}
                </div>
                <div class="booking-person"
                    :class="{ 'has-notes': booking.notes }"
    :title="booking.notes || ''"
    >{{ booking.booker }}

                </div>
              </div>
            </div>
            <div v-else class="no-bookings">
              <el-empty description="暂无预约" :image-size="40" />
            </div>
          </div>
        </el-card>
      </div>

      <div class="overview-summary">
        <el-card class="summary-card">
          <div class="summary-content">
            <div class="summary-item">
              <span class="summary-label">总预约数:</span>
              <span class="summary-value">{{ totalBookingsCount }}</span>
            </div>
            <div class="summary-item">
              <span class="summary-label">已使用棚景:</span>
              <span class="summary-value">{{ usedScenesCount }}</span>
            </div>
            <div class="summary-item">
              <span class="summary-label">空闲棚景:</span>
              <span class="summary-value">{{ freeScenesCount }}</span>
            </div>
          </div>
        </el-card>
      </div>
    </div>

    <!-- 日历视图 -->
    <div v-else-if="activeDimension === 'calendar'" class="dimension-container">
      <div class="dimension-header">
        <h2>日历视图</h2>
        <div class="dimension-controls">
          <el-date-picker
            v-model="currentDate"
            type="month"
            placeholder="选择月份"
            size="small"
            @change="fetchCalendar"
          />
          <el-button @click="goToToday" type="primary" plain size="small">
            今天
          </el-button>
        </div>
      </div>

      <!-- 日历上方的总览 -->
      <div class="calendar-overview">
        <div
          v-for="scene in scenes.slice(0, isMobile ? 4 : scenes.length)"
          :key="scene.id"
          class="overview-item"
        >
          <el-tag :type="getTagType(scene.name)" size="small" class="scene-tag">
            {{ scene.name }}
          </el-tag>
          <span class="overview-count"
            >{{ getCalendarOverviewCount(scene.id) }}个</span
          >
        </div>
      </div>

      <el-calendar v-model="currentDate" class="custom-calendar">
        <template #date-cell="{ data }">
          <div class="calendar-date" @click="handleDateClick(data.date)">
            <div class="date-header">
              <span class="date-number" :class="{ today: isToday(data.date) }">
                {{ data.day.split("-")[2] }}
              </span>
            </div>
            <div v-if="getDateBookings(data.date)" class="booking-indicators">
              <div
                v-for="(item, index) in getDateBookings(data.date).slice(
                  0,
                  isMobile ? 2 : 3
                )"
                :key="index"
                class="booking-dot"
                :style="{ backgroundColor: getSceneColor(item.scene) }"
                :title="`${item.scene}: ${item.count}个预约`"
              ></div>
              <span
                v-if="getDateBookings(data.date).length > (isMobile ? 2 : 3)"
                class="more-count"
              >
                +{{ getDateBookings(data.date).length - (isMobile ? 2 : 3) }}
              </span>
            </div>
          </div>
        </template>
      </el-calendar>
    </div>

    <!-- 时间线视图 -->
    <div v-else-if="activeDimension === 'timeline'" class="dimension-container">
      <div class="dimension-header">
        <h2>时间线视图</h2>
        <div class="dimension-controls">
          <el-date-picker
            v-model="selectedDate"
            type="date"
            placeholder="选择日期"
            size="small"
            @change="updateTimeline"
          />
          <el-select
            v-model="selectedSceneId"
            placeholder="选择棚景"
            clearable
            size="small"
            style="width: 120px"
          >
            <el-option
              v-for="scene in scenes"
              :key="scene.id"
              :label="scene.name"
              :value="scene.id"
            />
          </el-select>
        </div>
      </div>

      <div class="timeline-header">
        <div class="date-info">
          <span class="date-label">日期:</span>
          <span class="date-value">{{ formatDateDisplay(selectedDate) }}</span>
        </div>
        <div class="booking-info">
          <span class="total-label">总预约:</span>
          <span class="total-value">{{ selectedDateBookings.length }}个</span>
        </div>
      </div>

      <div v-if="selectedDate" class="scene-columns">
        <div
          v-for="scene in filteredScenes"
          :key="scene.id"
          class="scene-column"
        >
          <div class="scene-header">
            <h4>{{ scene.name }}</h4>
            <span class="scene-count">
              {{ getSceneBookingsForDate(scene.id).length }}个预约
            </span>
          </div>
          <div class="timeline">
            <div
              v-for="timeSlot in getVisibleTimeSlots(scene.id)"
              :key="timeSlot.time"
              class="time-slot"
              :class="{
                booked: isBooked(scene.id, timeSlot.time),
                current: isCurrentTime(timeSlot.time),
              }"
              @click="showBookingDetail(scene.id, timeSlot.time)"
            >
              <div class="time-label">
                {{ isMobile ? timeSlot.time : timeSlot.display }}
              </div>
              <div
                v-if="getBookingAt(scene.id, timeSlot.time)"
                class="booking-info"
              >
                <div class="booker-name" 
                :class="{ 'has-notes': getBookingAt(scene.id, timeSlot.time)?.notes }"
    :title="getBookingAt(scene.id, timeSlot.time)?.notes || ''">
                  {{ getBookingAt(scene.id, timeSlot.time)?.booker }}
                </div>
                <div class="booker-time">
                  {{ getBookingAt(scene.id, timeSlot.time)?.start_time }} -
                  {{ getBookingAt(scene.id, timeSlot.time)?.end_time }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div v-else class="empty-state">
        <el-empty description="请选择日期以查看时间线" :image-size="80" />
      </div>
    </div>

    <!-- 表格视图 -->
    <div
      v-else-if="activeDimension === 'table'"
      class="dimension-container full-width"
    >
      <div class="dimension-header">
        <h2>预约记录</h2>
        <div class="dimension-controls">
          <div class="mobile-search" v-if="isMobile">
            <el-input
              v-model="searchKeyword"
              placeholder="搜索"
              size="small"
              clearable
              @input="handleSearch"
            >
              <template #prefix>
                <el-icon><Search /></el-icon>
              </template>
            </el-input>
          </div>
          <div class="pc-controls" v-else>
            <el-input
              v-model="searchKeyword"
              placeholder="搜索约棚人"
              size="small"
              clearable
              @input="handleSearch"
              style="flex: 1; min-width: 200px"
            />
            <el-date-picker
              v-model="filterDate"
              type="date"
              placeholder="筛选日期"
              size="small"
              clearable
              @change="handleSearch"
              style="width: 140px"
            />
            <el-select
              v-model="filterSceneId"
              placeholder="筛选棚景"
              clearable
              size="small"
              @change="handleSearch"
              style="width: 120px"
            >
              <el-option
                v-for="scene in scenes"
                :key="scene.id"
                :label="scene.name"
                :value="scene.id"
              />
            </el-select>
            <el-button @click="resetFilters" type="default" plain size="small">
              <el-icon><Refresh /></el-icon> 重置
            </el-button>
          </div>
        </div>
      </div>

      <div class="table-wrapper">
        <el-table
          :data="paginatedBookings"
          style="width: 100%"
          v-loading="loading"
        >
          <el-table-column
            prop="studio_date"
            label="到棚日期"


            sortable
          />
          <el-table-column
            prop="start_time"
            label="开始时间"


          />
          <el-table-column
            prop="end_time"
            label="结束时间"


          />
          <el-table-column
            prop="studio_scene_name"
            label="棚景"


          >
            <template #default="scope">
              <el-tag
                :type="getTagType(scope.row.studio_scene_name)"
                size="medium"
              >
                {{ scope.row.studio_scene_name }}
              </el-tag>
            </template>
          </el-table-column>
          <el-table-column
            prop="booker"
            label="约棚人"


          />
          <el-table-column
            prop="book_date"
            label="约棚日期"


          />


<el-table-column prop="notes" label="备注" width="180">
  <template #default="scope">
    <!-- 新添加：备注显示，有内容时显示，无内容显示"-" -->
    <div v-if="scope.row.notes && scope.row.notes.trim()" 
         class="notes-content"
         :title="scope.row.notes">
      <el-icon><Comment /></el-icon>
      <span>{{ truncateNotes(scope.row.notes) }}</span>
    </div>
    <span v-else class="no-notes">-</span>
  </template>
</el-table-column>

          <!-- <el-table-column
            prop="created_at"
            label="创建时间"
            width="160"
            align="center"
          /> -->
          <el-table-column
            label="操作"
            fixed="right"
            width="100"
          >
            <template #default="scope">
              <div class="table-actions">
                <el-button circle
                  type="primary"
                  size="small"
                  @click="editBooking(scope.row)"
                  ><El-Icon><Edit/></El-Icon></el-button
                >
                <el-button circle
                  type="danger"
                  size="small"
                  @click="deleteBooking(scope.row.id)"
                  ><El-Icon><Delete/></El-Icon></el-button
                >
              </div>
            </template>
          </el-table-column>
        </el-table>
      </div>

      <div class="table-footer">
        <el-pagination
          v-model:current-page="currentPage"
          v-model:page-size="pageSize"
          :page-sizes="[10, 20, 50, 100]"
          layout="total, sizes, prev, pager, next, jumper"
          :total="filteredBookings.length"
          @size-change="handleSizeChange"
          @current-change="handleCurrentChange"
          background
        />
      </div>
    </div>

    <!-- 统计视图 -->
<div v-else-if="activeDimension === 'stats'" class="dimension-container stats-container">
  <div class="dimension-header">
    <h2>数据统计</h2>
    <div class="dimension-controls">
      <el-select v-model="statsTimeRange" placeholder="选择时间段" @change="fetchStatistics" size="small" style="width:100px">
        <el-option label="本周" value="week"></el-option>
        <el-option label="本月" value="month"></el-option>
        <el-option label="本年" value="year"></el-option>
        <el-option label="自定义" value="custom"></el-option>
      </el-select>
      
      <el-date-picker
        v-if="statsTimeRange === 'custom'"
        v-model="customDateRange"
        type="daterange"
        range-separator="至"
        start-placeholder="开始日期"
        end-placeholder="结束日期"
        @change="fetchStatistics"
        style="width: 250px;"
      />
      
      <el-select v-model="statsDimension" placeholder="统计维度" @change="fetchStatistics" size="small" style="width:100px">
        <el-option label="按棚景统计" value="scene"></el-option>
        <el-option label="按约棚人统计" value="booker"></el-option>
        <el-option label="按日期统计" value="date"></el-option>
      </el-select>
    </div>
  </div>
  
  <!-- 统计数据展示 -->
  <div class="stats-content">
    <!-- 图表区域 -->
    <div class="stats-charts">
      <el-card class="chart-card">
        <template #header>
          <div class="chart-header">
            <span>{{ getChartTitle() }}</span>
            
          </div>
        </template>
        <div ref="chartRef" class="chart-container" style="height: 400px;"></div>
      </el-card>
    </div>
    
    <!-- 数据表格 -->
    <div class="stats-table">
      <el-card class="table-card">
        <template #header>
          <span>详细数据</span>
        </template>
        <el-table :data="statsData" v-loading="statsLoading" stripe border>
          <el-table-column 
            v-if="statsDimension === 'scene'" 
            prop="name" 
            label="棚景" 
            width="120"
          >
            <template #default="scope">
              <el-tag :type="getTagType(scope.row.name)">
                {{ scope.row.name }}
              </el-tag>
            </template>
          </el-table-column>
          
          <el-table-column 
            v-if="statsDimension === 'booker'" 
            prop="name" 
            label="约棚人" 
            width="120"
          />
          
          <el-table-column 
            v-if="statsDimension === 'date'" 
            prop="name" 
            label="日期" 
            width="120"
          />
          
          <el-table-column prop="count" label="预约次数" width="100" sortable>
            <template #default="scope">
              <span class="stat-highlight">{{ scope.row.count }}</span> 次
            </template>
          </el-table-column>
          
          <el-table-column prop="totalHours" label="总时长" width="120" sortable>
            <template #default="scope">
              <span class="stat-highlight">{{ scope.row.totalHours.toFixed(1) }}</span> 小时
            </template>
          </el-table-column>
          
          <el-table-column prop="avgDuration" label="平均时长" width="120" sortable>
            <template #default="scope">
              <span class="stat-highlight">{{ scope.row.avgDuration.toFixed(1) }}</span> 小时
            </template>
          </el-table-column>
          
          <el-table-column prop="usageRate" label="使用率" width="120" sortable>
            <template #default="scope">
              <el-progress 
                :percentage="Math.min(scope.row.usageRate, 100)" 
                :status="getUsageRateStatus(scope.row.usageRate)"
              />
            </template>
          </el-table-column>
        </el-table>
      </el-card>
    </div>
    
    <!-- 关键指标卡片 -->
    <div class="stats-cards">
      <el-row :gutter="16">
        <el-col :span="6" v-for="metric in keyMetrics" :key="metric.name">
          <el-card class="metric-card" shadow="hover">
            <div class="metric-content">
              <div class="metric-value">{{ metric.value }}</div>
              <div class="metric-label">{{ metric.label }}</div>
              <div class="metric-trend" :class="metric.trend">
                <el-icon>
                  <CaretTop v-if="metric.trend === 'up'" />
                  <CaretBottom v-if="metric.trend === 'down'" />
                  <Minus v-if="metric.trend === 'stable'" />
                </el-icon>
                {{ metric.change }}
              </div>
            </div>
          </el-card>
        </el-col>
      </el-row>
    </div>
  </div>
</div>

    <!-- 新增/编辑预约对话框 -->
    <el-dialog
      v-model="showAddDialog"
      :title="editingId ? '编辑预约' : '新增预约'"
      :width="isMobile ? '90%' : '600px'"
      @closed="resetForm"
      class="booking-dialog"
    >
      <el-form :model="form" label-width="80px" :rules="rules" ref="formRef">
        <el-form-item label="到棚日期" prop="studio_date">
          <el-date-picker
            v-model="form.studio_date"
            type="date"
            placeholder="选择日期"
            value-format="YYYY-MM-DD"
            style="width: 100%"
            size="small"
          />
        </el-form-item>
        <el-row :gutter="isMobile ? 0 : 20">
          <el-col :span="isMobile ? 24 : 12">
            <el-form-item label="开始时间" prop="start_time">
              <el-select
                v-model="form.start_time"
                placeholder="开始时间"
                style="width: 100%"
                size="small"
              >
                <el-option
                  v-for="slot in allTimeSlots"
                  :key="slot.time"
                  :label="slot.display"
                  :value="slot.time"
                />
              </el-select>
            </el-form-item>
          </el-col>
          <el-col :span="isMobile ? 24 : 12">
            <el-form-item label="结束时间" prop="end_time">
              <el-select
                v-model="form.end_time"
                placeholder="结束时间"
                style="width: 100%"
                size="small"
              >
                <el-option
                  v-for="slot in allTimeSlots"
                  :key="slot.time"
                  :label="slot.display"
                  :value="slot.time"
                />
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>
        <el-form-item label="棚景" prop="studio_scene_id">
          <el-select
            v-model="form.studio_scene_id"
            placeholder="选择棚景"
            style="width: 100%"
            size="small"
          >
            <el-option
              v-for="scene in scenes"
              :key="scene.id"
              :label="scene.name"
              :value="scene.id"
            />
          </el-select>
        </el-form-item>
        <el-form-item label="约棚人" prop="booker">
          <el-input v-model="form.booker" placeholder="输入姓名" size="small" />
        </el-form-item>


<!-- 新添加：备注字段 -->
    <el-form-item label="备注" prop="notes">
      <el-input
        v-model="form.notes"
        type="textarea"
        placeholder="请输入备注信息，如：需要使用哪些布景、特殊要求等"
        :rows="3"
        maxlength="200"
        show-word-limit
      />
    </el-form-item>
    <!-- 备注字段结束 -->

    <!-- 新添加：快捷输入选项 -->
  <div class="quick-notes">
    <div class="quick-notes-label">常用备注：</div>
    <div class="quick-notes-buttons">
      <el-tag
        v-for="(quickNote, index) in quickNotes"
        :key="index"
        class="quick-note-tag"
        @click="addQuickNote(quickNote)"
      >
        {{ quickNote }}
      </el-tag>
    </div>
  </div>



      </el-form>



      <template #footer>
        <span class="dialog-footer">
          <el-button @click="showAddDialog = false" size="small"
            >取消</el-button
          >
          <el-button
            type="primary"
            @click="submitForm"
            :loading="saving"
            size="small"
          >
            保存
          </el-button>
        </span>
      </template>
    </el-dialog>

    
    <!-- 棚景管理对话框 -->
     <!--
    <el-dialog
      v-model="showSceneDialog"
      title="棚景管理"
      :width="isMobile ? '90%' : '600px'"
      class="scene-dialog"
    >
      <div class="scene-management">
        <div class="scene-list">
          <div v-for="scene in scenes" :key="scene.id" class="scene-item">
            <div class="scene-info">
              <div
                class="color-indicator"
                :style="{ backgroundColor: getSceneColor(scene.name) }"
              ></div>
              <span class="scene-name">{{ scene.name }}</span>
              <el-tag v-if="scene.is_default" size="small" type="info"
                >默认</el-tag
              >
            </div>
            <el-button
              size="small"
              type="danger"
              @click="deleteScene(scene.id)"
              :disabled="scene.is_default"
              plain
            >
              删除
            </el-button>
          </div>
        </div>

        <div class="add-scene-form">
          <h4>添加新棚景</h4>
          <el-form :model="newSceneForm" :rules="sceneRules" ref="sceneFormRef">
            <el-form-item prop="name">
              <el-input
                v-model="newSceneForm.name"
                placeholder="输入棚景名称"
                size="small"
              >
                <template #append>
                  <el-button
                    @click="addScene"
                    :loading="addingScene"
                    type="primary"
                    size="small"
                  >
                    添加
                  </el-button>
                </template>
              </el-input>
            </el-form-item>
          </el-form>
        </div>
      </div>
    </el-dialog>
  -->

  <!-- 修改棚景管理对话框，添加隐藏选项 -->
<el-dialog v-model="showSceneDialog" title="棚景管理" width="800px">
  <div class="scene-management">
    <div class="scene-list">
      <el-table :data="allScenes" style="width: 100%" stripe>
        <el-table-column prop="id" label="ID" width="80" />
        <el-table-column prop="name" label="棚景名称" />
        <el-table-column label="状态" width="120">
          <template #default="scope">
            <div class="scene-status">
              <el-tag v-if="scope.row.is_default" size="small" type="info">默认</el-tag>
              <el-tag 
                v-if="scope.row.is_hidden" 
                size="small" 
                type="warning"
                style="margin-left: 4px;"
              >
                已隐藏
              </el-tag>
            </div>
          </template>
        </el-table-column>
        <el-table-column label="操作" width="180" fixed="right">
          <template #default="scope">
            <div class="scene-actions">
              <el-button 
                size="small" 
                :type="scope.row.is_hidden ? 'success' : 'warning'"
                @click="toggleSceneHidden(scope.row.id)"
                plain
              >
                {{ scope.row.is_hidden ? '显示' : '隐藏' }}
              </el-button>
              <el-button 
                size="small" 
                type="danger" 
                @click="deleteScene(scope.row.id)"
                :disabled="scope.row.is_default"
              >
                删除
              </el-button>
            </div>
          </template>
        </el-table-column>
      </el-table>
    </div>
    
    <div class="add-scene-form">
      <h4>添加新棚景</h4>
      <el-form :model="newSceneForm" :rules="sceneRules" ref="sceneFormRef">
        <el-form-item label="棚景名称" prop="name">
          <el-input 
            v-model="newSceneForm.name" 
            placeholder="输入棚景名称"
            style="width: 300px;"
          />
        </el-form-item>
        <el-form-item label="初始状态">
          <el-checkbox v-model="newSceneForm.is_hidden">添加后隐藏</el-checkbox>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="addScene" :loading="addingScene">
            添加
          </el-button>
        </el-form-item>
      </el-form>
    </div>
  </div>
</el-dialog>

    <!-- 移动端底部导航 -->
    <div class="mobile-bottom-nav" v-if="isMobile">
      <div
        class="nav-item"
        :class="{ active: activeDimension === 'overview' }"
        @click="activeDimension = 'overview'"
      >
        <el-icon><HomeFilled /></el-icon>
        <span>总览</span>
      </div>
      <div
        class="nav-item"
        :class="{ active: activeDimension === 'calendar' }"
        @click="activeDimension = 'calendar'"
      >
        <el-icon><Calendar /></el-icon>
        <span>日历</span>
      </div>
      <div
        class="nav-item"
        :class="{ active: activeDimension === 'timeline' }"
        @click="activeDimension = 'timeline'"
      >
        <el-icon><Clock /></el-icon>
        <span>时间线</span>
      </div>
      <div
        class="nav-item"
        :class="{ active: activeDimension === 'table' }"
        @click="activeDimension = 'table'"
      >
        <el-icon><Grid /></el-icon>
        <span>表格</span>
      </div>
    </div>
  </div>

  <!-- 预约详情弹出框 -->
  <el-dialog
    v-model="showBookingDetailDialog"
    :title="`预约详情`"
    width="400px"
    center
  >
    <div v-if="selectedBooking" class="booking-detail-content">
      <el-descriptions :column="1" border size="default">
        <el-descriptions-item label="棚景">
          <el-tag
            :type="getTagType(selectedBooking.studio_scene)"
            size="medium"
          >
            {{ selectedBooking.studio_scene_name }}棚
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item label="到棚日期">
          {{ selectedBooking.studio_date }}
          <el-tag
            v-if="isToday(selectedBooking.studio_date)"
            type="info"
            size="small"
            >今天</el-tag
          >
        </el-descriptions-item>
        <el-descriptions-item label="预约时间段">
          <div class="time-period">
            <span class="time-badge start-time">{{
              selectedBooking.start_time
            }}</span>
            <span class="time-arrow">→</span>
            <span class="time-badge end-time">{{
              selectedBooking.end_time
            }}</span>
          </div>
          <div class="duration">
            共计
            {{
              calculateDuration(
                selectedBooking.start_time,
                selectedBooking.end_time
              )
            }}
            小时
          </div>
        </el-descriptions-item>
        <el-descriptions-item label="约棚人">
          <div class="booker-info">
            <el-icon><User /></el-icon>
            <span>{{ selectedBooking.booker }}</span>
          </div>
        </el-descriptions-item>
        <el-descriptions-item label="约棚日期">
          <div class="book-date-info">
            <el-icon><Calendar /></el-icon>
            <span>{{ selectedBooking.book_date }}</span>
            <el-tag
              v-if="isToday(selectedBooking.book_date)"
              type="success"
              size="small"
              >今日预约</el-tag
            >
          </div>
        </el-descriptions-item>
        <el-descriptions-item label="预约状态">
          <el-tag :type="getBookingStatus(selectedBooking)" size="medium">
            {{ getBookingStatusText(selectedBooking) }}
          </el-tag>
        </el-descriptions-item>
        <el-descriptions-item
          label="创建时间"
          v-if="selectedBooking.created_at"
        >
          <div class="created-time">
            <el-icon><Clock /></el-icon>
            <span>{{ formatDateTime(selectedBooking.created_at) }}</span>
          </div>
        </el-descriptions-item>


<!-- 预约详情对话框，添加备注显示 -->
<el-descriptions-item label="备注" v-if="selectedBooking.notes && selectedBooking.notes.trim()">
  <div class="notes-detail">
    <el-icon><Comment /></el-icon>
    <span>{{ selectedBooking.notes }}</span>
  </div>
</el-descriptions-item>

      </el-descriptions>

      <div class="booking-actions" v-if="!isMobile">
        <el-button type="primary" @click="editSelectedBooking" plain>
          <el-icon><Edit /></el-icon> 编辑预约
        </el-button>
        <el-button
          type="danger"
          @click="deleteBooking(selectedBooking.id)"
          plain
        >
          <el-icon><Delete /></el-icon> 删除预约
        </el-button>
      </div>
    </div>
    <div v-else>
      <el-empty description="未找到预约信息" />
    </div>

    <template #footer v-if="isMobile">
      <div class="mobile-booking-actions">
        <el-button type="primary" @click="editSelectedBooking" size="small">
          <el-icon><Edit /></el-icon> 编辑
        </el-button>
        <el-button
          type="danger"
          @click="deleteBooking(selectedBooking.id)"
          size="small"
        >
          <el-icon><Delete /></el-icon> 删除
        </el-button>
        <el-button @click="showBookingDetailDialog = false" size="small"
          >关闭</el-button
        >
      </div>
    </template>
  </el-dialog>
</template>

<script setup>
import { ref, computed, onMounted, watch, onUnmounted,nextTick } from "vue";
import { ElMessage, ElMessageBox } from "element-plus";
import {
  Plus,
  Setting,
  Refresh,
  Search,
  Edit,
  Delete,
  Menu,
  HomeFilled,
  Calendar,
  Clock,
  Grid,
} from "@element-plus/icons-vue";
import axios from "axios";

// 创建 axios 实例
const api = axios.create({
  baseURL: "/api", 
  // baseURL: 'http://39.107.248.76:5003/api',
  timeout: 5000,
  headers: {
    "Content-Type": "application/json",
  },
});

// 响应拦截器
api.interceptors.response.use(
  (response) => response,
  (error) => {
    console.error("API Error:", error);
    if (error.response) {
      ElMessage.error(`请求失败: ${error.response.status}`);
    } else if (error.request) {
      ElMessage.error("网络连接失败");
    } else {
      ElMessage.error(`请求配置错误`);
    }
    return Promise.reject(error);
  }
);

// 响应式屏幕检测
const isMobile = ref(window.innerWidth <= 768);
const showMobileMenu = ref(false);

const updateScreenSize = () => {
  isMobile.value = window.innerWidth <= 768;
};

onMounted(() => {
  window.addEventListener("resize", updateScreenSize);
});

onUnmounted(() => {
  window.removeEventListener("resize", updateScreenSize);
});

// 数据
const currentDate = ref(new Date());
const activeDimension = ref("overview");
const overviewDate = ref(new Date().toISOString().split("T")[0]);
const bookings = ref([]);
const calendarData = ref({});
const sceneBookings = ref({});
const showAddDialog = ref(false);
const showSceneDialog = ref(false);
const showDateDetailDialog = ref(false);
const showBookingDetailDialog = ref(false);
const selectedDate = ref(new Date().toISOString().split("T")[0]);
const selectedSceneId = ref("");
const selectedDateBookings = ref([]);
const selectedBooking = ref(null);
const editingId = ref(null);
const loading = ref(false);
const saving = ref(false);
const addingScene = ref(false);
const searchKeyword = ref("");
const filterDate = ref("");
const filterSceneId = ref("");
const currentPage = ref(1);
const pageSize = ref(20);
// const scenes = ref([]);
const formRef = ref();
const sceneFormRef = ref();

// 表单数据
const form = ref({
  book_date: new Date().toISOString().split("T")[0],
  studio_date: "",
  start_time: "",
  end_time: "",
  studio_scene_id: "",
  booker: "",
    notes: ''  // 新添加的备注字段

});

// const newSceneForm = ref({
//   name: "",
// });

// 表单验证规则
const rules = {
  studio_date: [{ required: true, message: "请选择日期", trigger: "blur" }],
  start_time: [{ required: true, message: "请选择开始时间", trigger: "blur" }],
  end_time: [
    { required: true, message: "请选择结束时间", trigger: "blur" },
    {
      validator: (rule, value, callback) => {
        if (form.value.start_time && value) {
          const start = convertTimeToMinutes(form.value.start_time);
          const end = convertTimeToMinutes(value);
          if (end <= start) {
            callback(new Error("结束时间必须晚于开始时间"));
          } else {
            callback();
          }
        } else {
          callback();
        }
      },
      trigger: "blur",
    },
  ],
  studio_scene_id: [{ required: true, message: "请选择棚景", trigger: "blur" }],
  booker: [{ required: true, message: "请输入姓名", trigger: "blur" }],
};

// 新添加：截断备注文本的函数
function truncateNotes(notes) {
  if (!notes) return ''
  if (notes.length > 30) {
    return notes.substring(0, 30) + '...'
  }
  return notes
}

const sceneRules = {
  name: [
    { required: true, message: "请输入棚景名称", trigger: "blur" },
    {
      validator: (rule, value, callback) => {
        if (value && scenes.value.some((scene) => scene.name === value)) {
          callback(new Error("该棚景已存在"));
        } else {
          callback();
        }
      },
      trigger: "blur",
    },
  ],
};

// 时间配置：所有可能的时间段
const allTimeSlots = computed(() => {
  const slots = [];
  // 简化显示，只显示常用时间段
  for (let hour = 8; hour <= 22; hour++) {
    slots.push({
      time: `${hour.toString().padStart(2, "0")}:00`,
      display: `${hour}:00`,
    });
    if (hour < 22) {
      slots.push({
        time: `${hour.toString().padStart(2, "0")}:30`,
        display: `${hour}:30`,
      });
    }
  }
  return slots;
});

// 计算属性
const filteredScenes = computed(() => {
  if (selectedSceneId.value) {
    const scene = scenes.value.find((s) => s.id == selectedSceneId.value);
    return scene ? [scene] : [];
  }
  return scenes.value;
});

const filteredBookings = computed(() => {
  let result = bookings.value;

  // 按日期筛选
  if (filterDate.value) {
    const filterDateStr = formatDate(filterDate.value);
    result = result.filter((item) => item.studio_date === filterDateStr);
  }

  // 按棚景筛选
  if (filterSceneId.value) {
    result = result.filter(
      (item) => item.studio_scene_id == filterSceneId.value
    );
  }

  // 按关键词搜索
  if (searchKeyword.value) {
    const keyword = searchKeyword.value.toLowerCase();
    result = result.filter(
      (item) =>
        item.booker.toLowerCase().includes(keyword) ||
        (item.studio_scene_name &&
          item.studio_scene_name.toLowerCase().includes(keyword))
    );
  }

  return result;
});

const paginatedBookings = computed(() => {
  const start = (currentPage.value - 1) * pageSize.value;
  const end = start + pageSize.value;
  return filteredBookings.value.slice(start, end);
});

// 总览统计
const totalBookingsCount = computed(() => {
  const dateStr = formatDate(overviewDate.value);
  return bookings.value.filter((b) => b.studio_date === dateStr).length;
});

const usedScenesCount = computed(() => {
  const dateStr = formatDate(overviewDate.value);
  const usedSceneIds = new Set(
    bookings.value
      .filter((b) => b.studio_date === dateStr)
      .map((b) => b.studio_scene_id)
  );
  return usedSceneIds.size;
});

const freeScenesCount = computed(() => {
  return Math.max(0, scenes.value.length - usedScenesCount.value);
});

// 获取指定日期棚景的预约
function getSceneBookingsForDate(sceneId) {
  const dateStr = formatDate(selectedDate.value);
  return bookings.value.filter(
    (b) => b.studio_scene_id == sceneId && b.studio_date === dateStr
  );
}

// 获取棚景的预约数量
function getSceneBookingCount(sceneId) {
  const dateStr = formatDate(overviewDate.value);
  return bookings.value.filter(
    (b) => b.studio_scene_id == sceneId && b.studio_date === dateStr
  ).length;
}

// 获取棚景的预约列表
function getSceneBookings(sceneId) {
  const dateStr = formatDate(overviewDate.value);
  return bookings.value.filter(
    (b) => b.studio_scene_id == sceneId && b.studio_date === dateStr
  );
}

// 获取日历总览数量
function getCalendarOverviewCount(sceneId) {
  const month = currentDate.value.getMonth() + 1;
  const year = currentDate.value.getFullYear();

  return bookings.value.filter((b) => {
    const date = new Date(b.studio_date);
    return (
      date.getMonth() + 1 === month &&
      date.getFullYear() === year &&
      b.studio_scene_id == sceneId
    );
  }).length;
}

// 获取指定棚景的可视时间槽位
// 修改 getVisibleTimeSlots 方法，直接返回所有时间段
function getVisibleTimeSlots(sceneId) {
  // 直接返回所有时间段（9:00-20:00，半小时间隔）
  const slots = [];
  for (let hour = 9; hour <= 20; hour++) {
    slots.push({
      time: `${hour.toString().padStart(2, "0")}:00`,
      display: `${hour}:00`,
    });
    if (hour < 20) {
      slots.push({
        time: `${hour.toString().padStart(2, "0")}:30`,
        display: `${hour}:30`,
      });
    }
  }
  return slots;
}

// 监听维度变化
watch(activeDimension, (newVal) => {
  if (newVal === "table") {
    fetchBookings();
  } else if (newVal === "calendar") {
    fetchCalendar();
  } else if (newVal === "timeline" && selectedDate.value) {
    updateTimeline();
  } else if (newVal === "overview") {
    fetchOverview();
  }
});

// 监听选择日期变化
watch(selectedDate, () => {
  if (activeDimension.value === "timeline") {
    updateTimeline();
  }
});

// 监听总览日期变化
watch(overviewDate, () => {
  if (activeDimension.value === "overview") {
    fetchOverview();
  }
});

// 获取数据
/*
async function fetchScenes() {
  try {
    const response = await api.get("/scenes");
    scenes.value = response.data;
  } catch (error) {
    console.error("获取棚景数据失败:", error);
  }
}
  */


  // 修改：添加新的数据和方法
const allScenes = ref([]) // 包含所有棚景（包括隐藏的）
const scenes = ref([])    // 只包含未隐藏的棚景

// 修改：获取棚景数据时区分
async function fetchScenes() {
  try {
    // 获取所有棚景（包括隐藏的）
    const allResponse = await api.get('/scenes?include_hidden=true')
    allScenes.value = allResponse.data
    
    // 获取未隐藏的棚景
    const visibleResponse = await api.get('/scenes?include_hidden=false')
    scenes.value = visibleResponse.data
  } catch (error) {
    console.error('获取棚景数据失败:', error)
  }
}

// 新添加：切换棚景隐藏状态
async function toggleSceneHidden(sceneId) {
  try {
    const response = await api.post(`/scenes/${sceneId}/toggle-hidden`)
    ElMessage.success(response.data.message)
    
    // 刷新棚景列表
    await fetchScenes()
  } catch (error) {
    console.error('切换隐藏状态失败:', error)
    if (error.response?.data?.error) {
      ElMessage.error(error.response.data.error)
    }
  }
}

// 修改：添加棚景表单数据
const newSceneForm = ref({
  name: '',
  is_hidden: false
})

// 修改：添加棚景时包含隐藏状态
async function addScene() {
  if (!sceneFormRef.value) return
  
  try {
    await sceneFormRef.value.validate()
    addingScene.value = true
    
    await api.post('/scenes', newSceneForm.value)
    ElMessage.success('添加成功')
    
    // 刷新棚景列表
    await fetchScenes()
    newSceneForm.value = { name: '', is_hidden: false }
    
  } catch (error) {
    if (error.response?.data?.error) {
      ElMessage.error(error.response.data.error)
    }
  } finally {
    addingScene.value = false
  }
}

async function fetchBookings() {
  loading.value = true;
  try {
    const response = await api.get("/bookings");
    bookings.value = response.data;
  } catch (error) {
    console.error("获取数据失败:", error);
  } finally {
    loading.value = false;
  }
}

async function fetchCalendar() {
  try {
    const response = await api.get("/calendar");
    calendarData.value = response.data;
  } catch (error) {
    console.error("获取日历数据失败:", error);
  }
}

async function fetchOverview() {
  try {
    const dateStr = formatDate(overviewDate.value);
    const response = await api.get(`/overview?date=${dateStr}`);
    sceneBookings.value = response.data;
  } catch (error) {
    console.error("获取总览数据失败:", error);
  }
}

// 保存预约
async function saveBooking() {
  saving.value = true;
  try {
    form.value.book_date = new Date().toISOString().split("T")[0];

    if (editingId.value) {
      await api.put(`/bookings/${editingId.value}`, form.value);
      ElMessage.success("更新成功");
    } else {
      await api.post("/bookings", form.value);
      ElMessage.success("创建成功");
    }

    showAddDialog.value = false;
    resetForm();

    // 重新加载数据
    fetchBookings();
    fetchCalendar();
    fetchOverview();
  } catch (error) {
    console.error("保存失败:", error);
    if (error.response?.data?.error) {
      ElMessage.error(error.response.data.error);
    }
  } finally {
    saving.value = false;
  }
}

// 表单提交
async function submitForm() {
  if (!formRef.value) return;

  try {
    await formRef.value.validate();
    await saveBooking();
  } catch (error) {
    if (error.errors) {
      ElMessage.warning("请填写完整信息");
    }
  }
}

// 删除预约
async function deleteBooking(id) {
  try {
    await ElMessageBox.confirm("确定删除该预约吗？", "确认删除", {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
      type: "warning",
    });

    await api.delete(`/bookings/${id}`);
    ElMessage.success("删除成功");
    fetchBookings();
    fetchCalendar();
    fetchOverview();
  } catch (error) {
    if (error !== "cancel") {
      console.error("删除失败:", error);
    }
  }
}

// 编辑预约
function editBooking(booking) {
  editingId.value = booking.id;
  form.value = {
    book_date: booking.book_date,
    studio_date: booking.studio_date,
    start_time: booking.start_time,
    end_time: booking.end_time,
    studio_scene_id: booking.studio_scene_id,
    booker: booking.booker,
        notes: booking.notes || ''  // 新添加，确保notes字段被设置

  };
  showAddDialog.value = true;
}

// 添加棚景
/*
async function addScene() {
  if (!sceneFormRef.value) return;

  try {
    await sceneFormRef.value.validate();
    addingScene.value = true;

    await api.post("/scenes", newSceneForm.value);
    ElMessage.success("添加成功");

    await fetchScenes();
    newSceneForm.value.name = "";
  } catch (error) {
    if (error.response?.data?.error) {
      ElMessage.error(error.response.data.error);
    }
  } finally {
    addingScene.value = false;
  }
}
*/


// 删除棚景
async function deleteScene(id) {
  try {
    await ElMessageBox.confirm("确定删除该棚景吗？", "确认删除", {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
      type: "warning",
    });

    await api.delete(`/scenes/${id}`);
    ElMessage.success("删除成功");

    await fetchScenes();
    await fetchBookings();
    await fetchCalendar();
  } catch (error) {
    if (error !== "cancel") {
      console.error("删除失败:", error);
    }
  }
}

// 重置表单
function resetForm() {
  editingId.value = null;
  form.value = {
    book_date: new Date().toISOString().split("T")[0],
    studio_date: "",
    start_time: "",
    end_time: "",
    studio_scene_id: "",
    booker: "",
  };

  if (formRef.value) {
    formRef.value.resetFields();
  }
}

// 维度切换处理
function handleDimensionChange(dimension) {
  activeDimension.value = dimension;
}

// 更新时间线
function updateTimeline() {
  if (selectedDate.value) {
    const dateStr = formatDate(selectedDate.value);
    selectedDateBookings.value = bookings.value.filter(
      (b) => b.studio_date === dateStr
    );
  }
}

// 处理搜索
function handleSearch() {
  currentPage.value = 1;
}

// 重置筛选
function resetFilters() {
  searchKeyword.value = "";
  filterDate.value = "";
  filterSceneId.value = "";
  currentPage.value = 1;
  fetchBookings();
}

// 分页处理
function handleSizeChange(val) {
  pageSize.value = val;
  currentPage.value = 1;
}

function handleCurrentChange(val) {
  currentPage.value = val;
}

// 格式化日期
function formatDate(date) {
  if (!date) return "";
  const d = new Date(date);
  return `${d.getFullYear()}-${(d.getMonth() + 1)
    .toString()
    .padStart(2, "0")}-${d.getDate().toString().padStart(2, "0")}`;
}

function formatDateDisplay(date) {
  if (!date) return "";
  const d = new Date(date);
  return `${d.getMonth() + 1}月${d.getDate()}日`;
}

// 转换时间为分钟数
function convertTimeToMinutes(timeStr) {
  if (!timeStr) return 0;
  const [hours, minutes] = timeStr.split(":").map(Number);
  return hours * 60 + minutes;
}

// 获取日期预约
function getDateBookings(date) {
  const dateStr = formatDate(date);
  return calendarData.value[dateStr];
}

// 是否是今天
function isToday(date) {
  const today = new Date();
  const checkDate = new Date(date);
  return (
    today.getDate() === checkDate.getDate() &&
    today.getMonth() === checkDate.getMonth() &&
    today.getFullYear() === checkDate.getFullYear()
  );
}

// 是否是当前时间
function isCurrentTime(time) {
  if (!selectedDate.value) return false;

  const now = new Date();
  const selectedDateObj = new Date(selectedDate.value);

  // 检查是否为同一天
  if (!isToday(selectedDateObj)) {
    return false;
  }

  const currentTime = `${now.getHours().toString().padStart(2, "0")}:${now
    .getMinutes()
    .toString()
    .padStart(2, "0")}`;
  const currentMinutes = convertTimeToMinutes(currentTime);
  const targetMinutes = convertTimeToMinutes(time);

  return Math.abs(currentMinutes - targetMinutes) <= 30;
}

// 检查时间段是否被预约
function isBooked(sceneId, time) {
  if (!selectedDate.value) return false;

  const dateStr = formatDate(selectedDate.value);
  const timeMinutes = convertTimeToMinutes(time);

  return bookings.value.some((b) => {
    if (b.studio_scene_id != sceneId || b.studio_date !== dateStr) return false;

    const startMinutes = convertTimeToMinutes(b.start_time);
    const endMinutes = convertTimeToMinutes(b.end_time);

    return timeMinutes >= startMinutes && timeMinutes < endMinutes;
  });
}

// 获取具体预约信息
function getBookingAt(sceneId, time) {
  if (!selectedDate.value) return null;

  const dateStr = formatDate(selectedDate.value);
  const timeMinutes = convertTimeToMinutes(time);

  return bookings.value.find((b) => {
    if (b.studio_scene_id != sceneId || b.studio_date !== dateStr) return false;

    const startMinutes = convertTimeToMinutes(b.start_time);
    const endMinutes = convertTimeToMinutes(b.end_time);

    return timeMinutes >= startMinutes && timeMinutes < endMinutes;
  });
}

// 处理日历日期点击
function handleDateClick(date) {
  selectedDate.value = formatDate(date);
  activeDimension.value = "timeline";
}

// 从总览跳转到时间线
function jumpToTimelineForDate(date, sceneName) {
  selectedDate.value = formatDate(date);
  const scene = scenes.value.find((s) => s.name === sceneName);
  if (scene) {
    selectedSceneId.value = scene.id;
  }
  activeDimension.value = "timeline";
}

// 返回今天
function goToToday() {
  currentDate.value = new Date();
  overviewDate.value = new Date().toISOString().split("T")[0];
  selectedDate.value = new Date().toISOString().split("T")[0];
  fetchCalendar();
  fetchOverview();
}

// 获取标签类型
function getTagType(sceneName) {
  if (!sceneName) return "";
  const scene = scenes.value.find((s) => s.name === sceneName);
  if (!scene) return "";

  const colorIndex = (scene.id - 1) % 5;
  const types = ["success", "warning", "danger", "info", ""];
  return types[colorIndex] || "";
}

// 获取棚景颜色
function getSceneColor(sceneName) {
  if (!sceneName) return "#909399";
  const scene = scenes.value.find((s) => s.name === sceneName);
  if (!scene) return "#909399";

  const colors = [
    "#67c23a",
    "#e6a23c",
    "#f56c6c",
    "#409EFF",
    "#909399",
    "#8e44ad",
    "#e74c3c",
    "#3498db",
    "#2ecc71",
    "#f39c12",
  ];
  return colors[(scene.id - 1) % colors.length] || "#909399";
}

// 显示预约详情
function showBookingDetail(scene, time) {
  const booking = getBookingAt(scene, time);
  if (booking) {
    selectedBooking.value = booking;
    showBookingDetailDialog.value = true;
  }
}

// 编辑选中的预约
function editSelectedBooking() {
  if (selectedBooking.value) {
    editBooking(selectedBooking.value);
    showBookingDetailDialog.value = false;
  }
}

// 计算时长
function calculateDuration(startTime, endTime) {
  const start = convertTimeToMinutes(startTime);
  const end = convertTimeToMinutes(endTime);
  const duration = (end - start) / 60;
  return duration.toFixed(1);
}

// 获取预约状态
function getBookingStatus(booking) {
  const now = new Date();
  const bookingDate = new Date(booking.studio_date);
  const today = new Date();

  // 重置时间为0点比较
  const todayStr = formatDate(today);
  const bookingDateStr = formatDate(bookingDate);

  if (bookingDateStr < todayStr) {
    return "success"; // 已完成
  } else if (bookingDateStr > todayStr) {
    return ""; // 待进行
  } else {
    // 今天，检查时间
    const currentTime = `${now.getHours().toString().padStart(2, "0")}:${now
      .getMinutes()
      .toString()
      .padStart(2, "0")}`;
    if (currentTime >= booking.end_time) {
      return "success"; // 已完成
    } else if (currentTime >= booking.start_time) {
      return "warning"; // 进行中
    } else {
      return "info"; // 待开始
    }
  }
}

// 获取预约状态文本
function getBookingStatusText(booking) {
  const status = getBookingStatus(booking);
  switch (status) {
    case "success":
      return "已完成";
    case "warning":
      return "进行中";
    case "info":
      return "待开始";
    default:
      return "待进行";
  }
}

// 格式化日期时间
function formatDateTime(dateTime) {
  if (!dateTime) return "";
  const d = new Date(dateTime);
  return d.toLocaleString("zh-CN", {
    year: "numeric",
    month: "2-digit",
    day: "2-digit",
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit",
  });
}



// 新添加：快捷备注选项数组（前端维护）
const quickNotes = [
  '白欧',
  '自己置景',
  '需帮忙置景',
  '团片',
]

// 新添加：添加快捷备注到备注框
function addQuickNote(note) {
  if (!form.value.notes) {
    form.value.notes = note
  } else {
    // 如果已有内容，用逗号分隔添加
    form.value.notes += `，${note}`
  }
  
  // 可选：自动滚动到输入框末尾
  nextTick(() => {
    const textarea = document.querySelector('.el-textarea__inner')
    if (textarea) {
      textarea.focus()
      textarea.setSelectionRange(textarea.value.length, textarea.value.length)
    }
  })
  
  ElMessage.success('已添加到备注')
}



// stats

import * as echarts from 'echarts'
import { CaretTop, CaretBottom, Minus } from '@element-plus/icons-vue'

// 新添加：统计相关数据
const statsTimeRange = ref('week')
const statsDimension = ref('scene')
const customDateRange = ref([])
const chartType = ref('bar')
const statsData = ref([])
const statsLoading = ref(false)
const keyMetrics = ref([])
const chartRef = ref(null)
let chartInstance = null

// 新添加：获取统计数据
async function fetchStatistics() {
  statsLoading.value = true
  try {
    const params = {
      dimension: statsDimension.value,
      range: statsTimeRange.value
    }
    
    if (statsTimeRange.value === 'custom' && customDateRange.value?.length === 2) {
      params.start_date = formatDate(customDateRange.value[0])
      params.end_date = formatDate(customDateRange.value[1])
    }
    
    const response = await api.get('/statistics', { params })
    statsData.value = response.data.stats
    keyMetrics.value = response.data.metrics
    
    // 渲染图表
    nextTick(() => {
      renderChart()
    })
  } catch (error) {
    console.error('获取统计数据失败:', error)
    // 使用模拟数据演示
    generateMockStats()
  } finally {
    statsLoading.value = false
  }
}

// 新添加：渲染图表
function renderChart() {
  if (!chartRef.value) return
  
  if (!chartInstance) {
    chartInstance = echarts.init(chartRef.value)
  }
  
  const option = {
    tooltip: {
      trigger: 'item',
      formatter: function(params) {
        return `${params.name}<br/>
                预约次数: ${params.data.count}次<br/>
                总时长: ${params.data.totalHours}小时<br/>
                使用率: ${params.data.usageRate}%`
      }
    },
    legend: {
      show: chartType.value === 'pie'
    },
    xAxis: {
      type: 'category',
      data: statsData.value.map(item => item.name),
      axisLabel: {
        rotate: 45
      }
    },
    yAxis: {
      type: 'value'
    },
    series: [{
      name: statsDimension.value === 'scene' ? '棚景预约' : 
            statsDimension.value === 'booker' ? '约棚人统计' : '日期统计',
      type: chartType.value,
      data: statsData.value.map(item => ({
        name: item.name,
        value: item.count,
        count: item.count,
        totalHours: item.totalHours,
        usageRate: item.usageRate
      })),
      itemStyle: {
        color: function(params) {
          const colors = ['#5470c6', '#91cc75', '#fac858', '#ee6666', '#73c0de', '#3ba272', '#fc8452', '#9a60b4']
          return colors[params.dataIndex % colors.length]
        }
      }
    }]
  }
  
  chartInstance.setOption(option)
  
  // 响应窗口大小变化
  window.addEventListener('resize', () => {
    chartInstance?.resize()
  })
}

// 新添加：生成模拟统计数据（用于演示）
function generateMockStats() {
  if (statsDimension.value === 'scene') {
    statsData.value = scenes.value.map(scene => ({
      name: scene.name,
      count: Math.floor(Math.random() * 20) + 5,
      totalHours: (Math.random() * 100 + 20).toFixed(1),
      avgDuration: (Math.random() * 3 + 1).toFixed(1),
      usageRate: Math.min((Math.random() * 80 + 20).toFixed(1), 100)
    }))
  } else if (statsDimension.value === 'booker') {
    const bookers = ['张三', '李四', '王五', '赵六', '钱七', '孙八']
    statsData.value = bookers.map(booker => ({
      name: booker,
      count: Math.floor(Math.random() * 15) + 3,
      totalHours: (Math.random() * 80 + 15).toFixed(1),
      avgDuration: (Math.random() * 4 + 1).toFixed(1),
      usageRate: Math.min((Math.random() * 70 + 30).toFixed(1), 100)
    }))
  }
  
  keyMetrics.value = [
    { label: '总预约数', value: '128', trend: 'up', change: '+12%' },
    { label: '总时长', value: '456.5小时', trend: 'up', change: '+8%' },
    { label: '平均使用率', value: '68.2%', trend: 'stable', change: '+1.2%' },
    { label: '活跃棚景', value: '8个', trend: 'stable', change: '0%' }
  ]
  
  nextTick(() => {
    renderChart()
  })
}

// 新添加：获取图表标题
function getChartTitle() {
  const rangeMap = { week: '本周', month: '本月', year: '本年', custom: '自定义' }
  const dimensionMap = { scene: '棚景', booker: '约棚人', date: '日期' }
  return `${rangeMap[statsTimeRange.value]}${dimensionMap[statsDimension.value]}统计`
}

// 新添加：获取使用率状态
function getUsageRateStatus(rate) {
  if (rate >= 80) return 'success'
  if (rate >= 60) return 'warning'
  return 'exception'
}

// 监听统计视图激活
watch(() => activeDimension.value, (newVal) => {
  if (newVal === 'stats') {
    fetchStatistics()
  }
})


onMounted(() => {
  fetchScenes().then(() => {
    fetchBookings();
    fetchCalendar();
    fetchOverview();
  });
});
</script>

<style scoped>
.studio-booking {
  padding: 0;
  width: 100%;
  min-height: 100vh;
  background-color: #f5f7fa;
  box-sizing: border-box;
  padding-bottom: 60px; /* 为底部导航留出空间 */
}

/* 移动端顶部导航 */
.mobile-nav {
  background: linear-gradient(135deg, #409eff, #67c23a);
  color: white;
  padding: 12px 16px;
  position: sticky;
  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.mobile-nav-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.mobile-nav-header h1 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
}

.menu-icon {
  font-size: 20px;
  cursor: pointer;
  padding: 4px;
}

.mobile-menu {
  margin-top: 10px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  animation: slideDown 0.3s ease;
}

.mobile-menu-item {
  width: 100%;
  justify-content: center;
}

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* PC端头部 */
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding: 20px;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  width: 100%;
  box-sizing: border-box;
}

.header h1 {
  margin: 0;
  color: #409eff;
  font-size: 24px;
}

.header-controls {
  display: flex;
  gap: 10px;
}

/* 维度切换器 */
.dimension-switcher {
  margin: 0;
  background-color: #fff;
  padding: 8px 12px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.1);
  position: sticky;
  top: 0;
  z-index: 999;
}

:deep(.el-tabs__nav-wrap) {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

:deep(.el-tabs__nav) {
  flex-wrap: nowrap;
}

:deep(.el-tabs__item) {
  padding: 0 16px;
  font-size: 14px;
}

/* 通用容器样式 */
.dimension-container {
  background-color: #fff;
  padding: 16px;
  margin: 8px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  width: calc(100% - 16px);
  box-sizing: border-box;
}

.dimension-container.full-width {
  padding: 0;
  margin: 8px;
  overflow: hidden;
}

.dimension-container.full-width .dimension-header {
  padding: 16px;
  background: #fff;
}

.dimension-container.full-width .table-footer {
  padding: 12px;
  background: #fff;
}

.dimension-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
  flex-wrap: wrap;
  gap: 12px;
}

.dimension-header h2 {
  margin: 0;
  color: #606266;
  font-size: 16px;
  font-weight: 600;
}

.dimension-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

/* 总览样式 */
.overview-cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 12px;
  margin-bottom: 16px;
}

.overview-card {
  cursor: pointer;
  transition: all 0.3s ease;
  border-radius: 8px;
  overflow: hidden;
}

.overview-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.overview-card-content {
  padding: 12px;
}

.scene-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
}

.scene-title h3 {
  margin: 0;
  font-size: 14px;
  color: #303133;
  font-weight: 500;
}

.booking-list {
  max-height: 120px;
  overflow-y: auto;
}

.booking-item {
  padding: 6px 0;
  border-bottom: 1px solid #f0f0f0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.booking-item:last-child {
  border-bottom: none;
}

.booking-time {
  font-size: 11px;
  color: #606266;
  font-weight: 500;
}

.booking-person {
  font-size: 11px;
  color: #909399;
  max-width: 60px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.no-bookings {
  padding: 8px 0;
}

.overview-summary {
  margin-top: 12px;
}

.summary-card {
  background: linear-gradient(135deg, #409eff, #67c23a);
  border-radius: 8px;
}

.summary-content {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  padding: 12px;
}

.summary-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.summary-label {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.9);
  margin-bottom: 4px;
}

.summary-value {
  font-size: 16px;
  font-weight: bold;
  color: #fff;
}

/* 日历样式 */
.calendar-overview {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 12px;
  padding: 8px;
  background-color: #f8f9fa;
  border-radius: 6px;
}

.overview-item {
  display: flex;
  align-items: center;
  gap: 4px;
}

.scene-tag {
  min-width: 60px;
  justify-content: center;
}

.overview-count {
  font-size: 11px;
  color: #606266;
  font-weight: 500;
}

.custom-calendar {
  font-size: 12px;
}

.calendar-date {
  height: 100%;
  padding: 4px;
  min-height: 60px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.calendar-date:hover {
  background-color: #f5f7fa;
}

.date-header {
  text-align: center;
  margin-bottom: 4px;
}

.date-number {
  display: inline-block;
  width: 24px;
  height: 24px;
  line-height: 24px;
  font-size: 12px;
  font-weight: 500;
  color: #303133;
  border-radius: 50%;
}

.date-number.today {
  background-color: #409eff;
  color: white;
}

.booking-indicators {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2px;
  margin-top: 2px;
}

.booking-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  display: inline-block;
}

.more-count {
  font-size: 10px;
  color: #909399;
  margin-left: 2px;
}

/* 时间线样式 */
.timeline-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
  padding: 8px;
  background-color: #f8f9fa;
  border-radius: 6px;
}

.date-info,
.booking-info {
  display: flex;
  align-items: center;
  gap: 6px;
}

.date-label,
.total-label {
  font-size: 12px;
  color: #909399;
}

.date-value {
  font-size: 14px;
  font-weight: 600;
  color: #409eff;
}

.total-value {
  font-size: 14px;
  font-weight: 600;
  color: #67c23a;
}

.scene-columns {
  display: flex;
  gap: 12px;
  overflow-x: auto;
  overflow-y: auto;
  padding-bottom: 8px;
  -webkit-overflow-scrolling: touch;
}

.scene-column {
  flex: 0 0 280px;
  min-width: 280px;
}

.scene-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8px;
  padding: 8px;
  background-color: #ecf5ff;
  border-radius: 4px;
  position: sticky;
  left: 0;
}

.scene-header h4 {
  margin: 0;
  color: #409eff;
  font-size: 14px;
  font-weight: 600;
}

.scene-count {
  font-size: 11px;
  color: #67c23a;
  background-color: rgba(103, 194, 58, 0.1);
  padding: 2px 6px;
  border-radius: 10px;
}

.timeline {
  border: 1px solid #e4e7ed;
  border-radius: 4px;
  overflow: hidden;

  overflow-y: auto;
}

.time-slot {
  height: 40px;
  border-bottom: 1px solid #e4e7ed;
  padding: 4px 6px;
  position: relative;
  cursor: pointer;
  transition: all 0.2s;
}

.time-slot:last-child {
  border-bottom: none;
}

.time-slot:hover {
  background-color: #f5f7fa;
}

.time-slot.booked {
  background-color: #f0f9eb;
  border-left: 3px solid #67c23a;
}

.time-slot.current {
  background-color: #ecf5ff;
  position: relative;
}

.time-slot.current::after {
  content: "";
  position: absolute;
  top: 2px;
  right: 2px;
  width: 6px;
  height: 6px;
  background-color: #409eff;
  border-radius: 50%;
}

.time-label {
  font-size: 11px;
  color: #909399;
  margin-bottom: 2px;
  font-weight: 500;
}

.booking-info {
  font-size: 10px;
  color: #606266;
}

.booker-name {
  font-weight: bold;
  margin-bottom: 1px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  font-size: 10px;
}

.booker-time {
  color: #909399;
  font-size: 9px;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.empty-state {
  padding: 40px 0;
  text-align: center;
}

/* 表格样式 */
.table-container {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

:deep(.el-table) {
  width: 100% !important;
  font-size: 12px;
}

:deep(.el-table__body-wrapper) {
  max-height: calc(100vh - 300px) !important;
  overflow-y: auto;
}

.table-actions {
  display: flex;
  gap: 4px;
}

.table-footer {
  padding: 12px;
  border-top: 1px solid #e4e7ed;
  display: flex;
  justify-content: center;
}

.mobile-search {
  width: 100%;
}

.pc-controls {
  display: flex;
  align-items: center;
  gap: 8px;
  flex-wrap: wrap;
}

/* 对话框样式 */
.booking-dialog,
.scene-dialog {
  border-radius: 12px;
  overflow: hidden;
}

:deep(.el-dialog__header) {
  padding: 16px 20px;
  background-color: #f5f7fa;
  margin-right: 0;
}

:deep(.el-dialog__body) {
  padding: 20px;
  max-height: 70vh;
  overflow-y: auto;
}

:deep(.el-dialog__footer) {
  padding: 12px 20px;
  background-color: #f5f7fa;
}

/* 棚景管理 */
.scene-management {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.scene-list {
  max-height: 300px;
  overflow-y: auto;
}

.scene-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px;
  border-bottom: 1px solid #f0f0f0;
}

.scene-item:last-child {
  border-bottom: none;
}

.scene-info {
  display: flex;
  align-items: center;
  gap: 8px;
}

.color-indicator {
  width: 16px;
  height: 16px;
  border-radius: 4px;
  border: 1px solid #dcdfe6;
}

.scene-name {
  font-size: 14px;
  color: #606266;
}

.add-scene-form {
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
}

.add-scene-form h4 {
  margin-top: 0;
  margin-bottom: 8px;
  color: #606266;
  font-size: 14px;
}

/* 移动端底部导航 */
.mobile-bottom-nav {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 8px 0;
  box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
  padding: 4px 12px;
  border-radius: 6px;
  transition: all 0.2s;
}

.nav-item.active {
  background-color: #ecf5ff;
  color: #409eff;
}

.nav-item .el-icon {
  font-size: 20px;
}

.nav-item span {
  font-size: 10px;
}

/* 滚动条优化 */
.scene-columns::-webkit-scrollbar,
.timeline::-webkit-scrollbar,
.booking-list::-webkit-scrollbar,
.scene-list::-webkit-scrollbar,
.table-container::-webkit-scrollbar {
  width: 4px;
  height: 4px;
}

.scene-columns::-webkit-scrollbar-track,
.timeline::-webkit-scrollbar-track,
.booking-list::-webkit-scrollbar-track,
.scene-list::-webkit-scrollbar-track,
.table-container::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 2px;
}

.scene-columns::-webkit-scrollbar-thumb,
.timeline::-webkit-scrollbar-thumb,
.booking-list::-webkit-scrollbar-thumb,
.scene-list::-webkit-scrollbar-thumb,
.table-container::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 2px;
}

.scene-columns::-webkit-scrollbar-thumb:hover,
.timeline::-webkit-scrollbar-thumb:hover,
.booking-list::-webkit-scrollbar-thumb:hover,
.scene-list::-webkit-scrollbar-thumb:hover,
.table-container::-webkit-scrollbar-thumb:hover {
  background: #a8a8a8;
}

/* 响应式设计 */
@media (min-width: 769px) {
  .studio-booking {
    padding: 20px;
    padding-bottom: 0;
  }

  .mobile-nav,
  .mobile-bottom-nav {
    display: none;
  }

  .dimension-switcher {
    margin-bottom: 20px;
    padding: 10px 20px;
    border-radius: 8px;
    position: static;
  }

  .dimension-container {
    padding: 20px;
    margin: 0 0 20px 0;
    border-radius: 8px;
  }

  .dimension-container.full-width {
    margin: 0 0 20px 0;
  }

  .overview-cards {
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
  }

  .scene-column {
    flex: 1;
    min-width: auto;
  }

  .time-slot {
    height: 50px;
    padding: 8px;
  }

  .mobile-search {
    display: none;
  }

  .pc-controls {
    display: flex;
  }
}

@media (max-width: 480px) {
  .overview-cards {
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  }

  .summary-content {
    grid-template-columns: repeat(3, 1fr);
  }

  .scene-column {
    flex: 0 0 260px;
    min-width: 260px;
  }

  .dimension-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .dimension-controls {
    width: 100%;
  }
}

@media (max-width: 768px) {
  .scene-columns {
    display: flex;
    flex-wrap: nowrap !important; /* 强制不换行 */
    gap: 8px !important; /* 减小间距 */
    padding: 0 4px !important;
    overflow-x: auto !important;
    -webkit-overflow-scrolling: touch;
  }

  .scene-column {
    min-width: 100px !important; /* 进一步缩小宽度 */
    max-width: 120px !important;
    flex-shrink: 0; /* 防止被压缩 */
  }

  .scene-column h4 {
    font-size: 12px !important;
    padding: 6px 4px !important;
    text-align: center;
    margin-bottom: 8px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .timeline {
    border: 1px solid #dcdfe6;
    border-radius: 4px;
    min-height: 400px;
  }

  .time-slot {
    height: 36px !important;
    padding: 4px !important;
    border-bottom: 1px solid #ebeef5;
  }

  .time-label {
    font-size: 10px !important;
    margin-bottom: 2px;
    color: #909399;
  }

  .booking-info {
    font-size: 9px !important;
  }

  .booker-name {
    font-size: 9px !important;
    font-weight: 600;
    line-height: 1.2;
    margin-bottom: 1px;
  }

  .booker-time {
    font-size: 8px !important;
    color: #67c23a;
  }
}

/* 预约详情对话框样式 */
.booking-detail-content {
  padding: 10px;
}

.time-period {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 8px;
}

.time-badge {
  padding: 6px 12px;
  border-radius: 4px;
  font-weight: bold;
  font-size: 14px;
}

.start-time {
  background-color: #ecf5ff;
  color: #409eff;
  border: 1px solid #d9ecff;
}

.end-time {
  background-color: #f0f9eb;
  color: #67c23a;
  border: 1px solid #e1f3d8;
}

.time-arrow {
  color: #909399;
  font-size: 16px;
}

.duration {
  font-size: 13px;
  color: #909399;
  text-align: center;
}

.booker-info,
.book-date-info,
.created-time {
  display: flex;
  align-items: center;
  gap: 8px;
}

.booker-info .el-icon,
.book-date-info .el-icon,
.created-time .el-icon {
  color: #909399;
}

.booking-actions {
  display: flex;
  justify-content: center;
  gap: 16px;
  margin-top: 20px;
  padding-top: 20px;
  border-top: 1px solid #ebeef5;
}

.mobile-booking-actions {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

/* 时间线样式优化 */
.time-slot {
  cursor: pointer;
  position: relative;
}

.time-slot.booked:hover {
  background-color: #e1f3d8 !important;
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(103, 194, 58, 0.2);
  transition: all 0.2s ease;
}

.time-slot.booked::after {
  content: "";
  position: absolute;
  top: 4px;
  right: 4px;
  width: 6px;
  height: 6px;
  background-color: #67c23a;
  border-radius: 50%;
  opacity: 0.8;
}

/* 移动端适配 */
@media (max-width: 768px) {
  :deep(.el-dialog) {
    width: 90% !important;
    margin-top: 5vh !important;
  }

  .booking-actions {
    flex-direction: column;
    gap: 10px;
  }

  .mobile-booking-actions {
    flex-direction: column;
    width: 100%;
  }

  .mobile-booking-actions .el-button {
    width: 100%;
    margin: 2px 0;
  }
}



/* 新添加：备注样式 */
.notes-content {
  display: flex;
  align-items: center;
  gap: 6px;
  color: #606266;
  cursor: default;
}

.notes-content .el-icon {
  color: #909399;
  font-size: 14px;
  flex-shrink: 0;
}

.notes-content span {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.no-notes {
  color: #c0c4cc;
  font-style: italic;
}

.notes-detail {
  background-color: #f8f9fa;
  padding: 8px 12px;
  border-radius: 4px;
  border-left: 3px solid #409EFF;
  display: flex;
  align-items: flex-start;
  gap: 8px;
}

.notes-detail .el-icon {
  color: #409EFF;
  margin-top: 2px;
  flex-shrink: 0;
}

.notes-detail span {
  color: #606266;
  line-height: 1.5;
  white-space: pre-wrap;
  word-break: break-word;
}


.copyright-badge {
  font-size: 12px;
  color: #909399;
  opacity: 0.7;
  padding: 2px 8px;
  border-left: 1px solid #e4e7ed;
  font-weight: normal;
}

/* 新添加：移动端头部版权标识样式 */
.mobile-header-title {
  display: flex;
  align-items: center;
  gap: 8px;
}

.mobile-copyright-badge {
  font-size: 11px;
  color: rgba(255, 255, 255, 0.8);
  opacity: 0.8;
  padding: 1px 6px;
  border-left: 1px solid rgba(255, 255, 255, 0.3);
  font-weight: normal;
}

/* 新添加：快捷备注样式 */
.quick-notes {
  margin-top: 10px;
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
  border: 1px solid #ebeef5;
}

.quick-notes-label {
  font-size: 13px;
  color: #606266;
  margin-bottom: 8px;
  font-weight: 500;
}

.quick-notes-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.quick-note-tag {
  cursor: pointer;
  transition: all 0.2s;
  padding: 4px 8px;
  font-size: 12px;
}

.quick-note-tag:hover {
  transform: translateY(-1px);
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  background-color: #ecf5ff;
  border-color: #409EFF;
  color: #409EFF;
}

.quick-note-icon {
  margin-left: 4px;
  font-size: 10px;
  vertical-align: -1px;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .quick-notes {
    padding: 8px;
  }
  
  .quick-notes-buttons {
    gap: 4px;
  }
  
  .quick-note-tag {
    font-size: 11px;
    padding: 3px 6px;
  }
}

/* 修改日历视图中非当前月日期的样式 */
:deep(.el-calendar-table:not(.is-range) td.prev) .date-number,
:deep(.el-calendar-table:not(.is-range) td.next) .date-number {
  color: #c0c4cc !important;  /* 非当前月的日期显示为灰色 */
  opacity: 0.6;
}

/* 可选：非当前月的整个日期格子样式 */
:deep(.el-calendar-table:not(.is-range) td.prev),
:deep(.el-calendar-table:not(.is-range) td.next) {
  background-color: #fafafa;
}

/* 可选：非当前月中的预约标签也变灰 */
:deep(.el-calendar-table:not(.is-range) td.prev) .booking-tag,
:deep(.el-calendar-table:not(.is-range) td.next) .booking-tag {
  opacity: 0.6;
  background-color: #f5f5f5;
}


/* 新添加：有备注的人名显示蓝色 */
.has-notes {
  color: #409EFF !important;
  font-weight: 600;
  cursor: help;
  position: relative;
}

/* 可选：添加小圆点标识 */
/* .has-notes::after {
  content: '●';
  color: #409EFF;
  font-size: 8px;
  margin-left: 4px;
  vertical-align: super;
} */

/* 鼠标悬停效果 */
.has-notes:hover {
  text-decoration: underline;
  opacity: 0.8;
}

/* 针对不同视图的调整 */
.booking-person.has-notes,
.booker-name.has-notes {
  color: #409EFF;
}

/* 表格中的样式调整 */
.el-table .has-notes {
  color: #409EFF;
  font-weight: 600;
}




/* 统计视图样式 */
.stats-container {
  min-height: 800px;
}

.stats-content {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chart-container {
  width: 100%;
}

.stat-highlight {
  font-weight: bold;
  color: #409EFF;
  font-size: 16px;
}

/* 指标卡片 */
.metric-card {
  transition: all 0.3s;
}

.metric-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 6px 18px rgba(0,0,0,0.1);
}

.metric-content {
  text-align: center;
  padding: 10px 0;
}

.metric-value {
  font-size: 28px;
  font-weight: bold;
  color: #409EFF;
  margin-bottom: 8px;
}

.metric-label {
  font-size: 14px;
  color: #909399;
  margin-bottom: 8px;
}

.metric-trend {
  font-size: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
}

.metric-trend.up {
  color: #67c23a;
}

.metric-trend.down {
  color: #f56c6c;
}

.metric-trend.stable {
  color: #e6a23c;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .stats-cards .el-col {
    margin-bottom: 12px;
  }
  
  .metric-value {
    font-size: 22px;
  }
  
  .chart-container {
    height: 300px;
  }
}
</style>
